# Drilling.Common/Review/CReviewRulePlanBuilder.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | d4c481c952d7c4c873497d61445fcb6d577aed14fa9a83277a5e0b4d1e3e62e0 |
| 파일 분류 | code |
| 원본 크기/행 | 26,279 bytes / 563 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs) |

## 파일의 역할과 읽는 순서

리뷰 계획·측정·결과 해석 계층입니다. 물리 이동 좌표와 Vision 식별 패킷, 측정 저장의 역할을 별도로 확인합니다.

![파일 관계도](../../../diagrams/files/b057b8df7221db58c3f9.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CReviewRulePlanBuilder | ClassDeclaration | 3–523 | CReviewRulePlanBuilder |
| CellSlice | RecordStructDeclaration | 486–486 | CellSlice |
| EN_REVIEW_CORRECTION_RULE | EnumDeclaration | 525–531 | EN_REVIEW_CORRECTION_RULE |
| EN_REVIEW_CORRECTION_SCOPE | EnumDeclaration | 533–537 | EN_REVIEW_CORRECTION_SCOPE |
| EN_REVIEW_REFERENCE_LINE | EnumDeclaration | 539–544 | EN_REVIEW_REFERENCE_LINE |
| ST_REVIEW_RULE_CONFIGURATION | RecordDeclaration | 546–556 | ST_REVIEW_RULE_CONFIGURATION |
| ST_REVIEW_RULE_TARGET | RecordDeclaration | 557–557 | ST_REVIEW_RULE_TARGET |
| ST_REVIEW_RULE_PLAN | RecordDeclaration | 558–562 | ST_REVIEW_RULE_PLAN |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Build | MethodDeclaration | L5–20 | Drilling.Common.Review.ST_REVIEW_RULE_PLAN Drilling.Common.Review.CReviewRulePlanBuilder.Build(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION) |
| BuildSimple | MethodDeclaration | L22–26 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildSimple(Drilling.Common.Review.ST_REVIEW_PLAN, string) |
| BuildRough | MethodDeclaration | L28–70 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildRough(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE, Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE) |
| BuildRoughByHeadCell | MethodDeclaration | L72–136 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildRoughByHeadCell(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) |
| ResolveRoughCellSelectionY | MethodDeclaration | L138–169 | System.Collections.Generic.Dictionary<int, double> Drilling.Common.Review.CReviewRulePlanBuilder.ResolveRoughCellSelectionY(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice>, System.Collections.Generic.IReadOnlyDictionary<int, (double MinY, double MaxY)>, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) |
| CellContainsHead | MethodDeclaration | L171–182 | bool Drilling.Common.Review.CReviewRulePlanBuilder.CellContainsHead(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int) |
| PreferRoughCellSelectionY | MethodDeclaration | L184–187 | bool Drilling.Common.Review.CReviewRulePlanBuilder.PreferRoughCellSelectionY(double, double, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) |
| TryGetCellYRange | MethodDeclaration | L189–214 | bool Drilling.Common.Review.CReviewRulePlanBuilder.TryGetCellYRange(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, out double, out double) |
| ResolveReferenceY | MethodDeclaration | L216–224 | double Drilling.Common.Review.CReviewRulePlanBuilder.ResolveReferenceY((double MinY, double MaxY), Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) |
| UpdateHeadRange | MethodDeclaration | L226–241 | void Drilling.Common.Review.CReviewRulePlanBuilder.UpdateHeadRange(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, System.Collections.Generic.IDictionary<int, (double MinY, double MaxY)>) |
| IsEarlierRoughPoint | MethodDeclaration | L243–267 | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsEarlierRoughPoint(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double) |
| BuildUnshiftedFine | MethodDeclaration | L269–276 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildUnshiftedFine(Drilling.Common.Review.ST_REVIEW_PLAN, int) |
| IsExecutablePoint | MethodDeclaration | L278–278 | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsExecutablePoint(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| BuildEdge | MethodDeclaration | L279–301 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildEdge(Drilling.Common.Review.ST_REVIEW_PLAN) |
| EnumerateCells | MethodDeclaration | L303–341 | System.Collections.Generic.IEnumerable<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice> Drilling.Common.Review.CReviewRulePlanBuilder.EnumerateCells(Drilling.Common.Review.ST_REVIEW_PLAN) |
| BuildFine | MethodDeclaration | L343–421 | Drilling.Common.Review.ST_REVIEW_RULE_PLAN Drilling.Common.Review.CReviewRulePlanBuilder.BuildFine(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION) |
| IsClean | LocalFunctionStatement | L353–367 | bool IsClean(int) |
| Nearest | LocalFunctionStatement | L381–382 | System.Collections.Generic.IEnumerable<int> Nearest(int, int, double) |
| Closest | LocalFunctionStatement | L383–387 | int Closest(int, int, double) |
| SelectInterior | LocalFunctionStatement | L388–401 | void SelectInterior(int, int) |
| EnumerateFineCells | MethodDeclaration | L423–444 | System.Collections.Generic.IEnumerable<(int CellNo, double[] Y, System.Func<int, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> GetRow)> Drilling.Common.Review.CReviewRulePlanBuilder.EnumerateFineCells(Drilling.Common.Review.ST_REVIEW_PLAN) |
| DistanceToRange | MethodDeclaration | L446–454 | double Drilling.Common.Review.CReviewRulePlanBuilder.DistanceToRange(double, double, double) |
| GetPoint | MethodDeclaration | L456–456 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) |
| FineCellRows | MethodDeclaration | L457–468 | System.Collections.Generic.IReadOnlyList<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> Drilling.Common.Review.CReviewRulePlanBuilder.FineCellRows(System.Collections.Generic.IReadOnlyList<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>, int, double, double) |
| CreateTarget | MethodDeclaration | L470–475 | Drilling.Common.Review.ST_REVIEW_RULE_TARGET Drilling.Common.Review.CReviewRulePlanBuilder.CreateTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string) |
| TryGetPoint | MethodDeclaration | L477–483 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.Common.Review.CReviewRulePlanBuilder.TryGetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, string) |
| CoordinateKey | MethodDeclaration | L485–485 | double Drilling.Common.Review.CReviewRulePlanBuilder.CoordinateKey(double) |
| SelectEdgeShotKeys | MethodDeclaration | L488–496 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.Common.Review.CReviewRulePlanBuilder.SelectEdgeShotKeys(Drilling.Common.Review.ST_REVIEW_PLAN) |
| SelectShotKey | LocalFunctionStatement | L490–493 | string SelectShotKey(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| SelectCenterShotKeys | MethodDeclaration | L498–506 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.Common.Review.CReviewRulePlanBuilder.SelectCenterShotKeys(Drilling.Common.Review.ST_REVIEW_PLAN) |
| SelectShotKey | LocalFunctionStatement | L500–503 | string SelectShotKey(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| IsCellEdgeShot | MethodDeclaration | L508–516 | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsCellEdgeShot(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| IsCellCenterShot | MethodDeclaration | L518–521 | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsCellCenterShot(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| Simple | EnumMemberDeclaration | L527–527 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE.Simple |
| Rough | EnumMemberDeclaration | L528–528 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE.Rough |
| Fine | EnumMemberDeclaration | L529–529 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE.Fine |
| Edge | EnumMemberDeclaration | L530–530 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE.Edge |
| Head | EnumMemberDeclaration | L535–535 | Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE.Head |
| HeadCell | EnumMemberDeclaration | L536–536 | Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE.HeadCell |
| First | EnumMemberDeclaration | L541–541 | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE.First |
| Center | EnumMemberDeclaration | L542–542 | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE.Center |
| Last | EnumMemberDeclaration | L543–543 | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE.Last |
| IsZeroLineFollowUp | PropertyDeclaration | L555–555 | bool Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION.IsZeroLineFollowUp |
| get_IsZeroLineFollowUp | GetAccessorDeclaration | L555–555 | bool Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION.IsZeroLineFollowUp.get |
| set_IsZeroLineFollowUp | InitAccessorDeclaration | L555–555 | void Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION.IsZeroLineFollowUp.init |
| ShotKeys | PropertyDeclaration | L560–560 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ShotKeys |
| get_ShotKeys | GetAccessorDeclaration | L560–560 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ShotKeys.get |
| ValidationMessage | PropertyDeclaration | L561–561 | string Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ValidationMessage |
| get_ValidationMessage | GetAccessorDeclaration | L561–561 | string Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ValidationMessage.get |
| set_ValidationMessage | InitAccessorDeclaration | L561–561 | void Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ValidationMessage.init |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `Build` · L5–20

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:5–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L5-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_RULE_PLAN Drilling.Common.Review.CReviewRulePlanBuilder.Build(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_RULE_PLAN |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| configuration | Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CAutoFineReviewCoordinator.cs:256–258](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L256-L258) | CReviewRulePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6474–6474](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6474-L6474) | CReviewRulePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:330–336](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L330-L336) | CReviewRulePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CMenuReview.cs:2359–2359](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.cs#L2359-L2359) | CReviewRulePlanBuilder.Build | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 7 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 9 | BuildFine | resolved | Drilling.Common.Review.ST_REVIEW_RULE_PLAN Drilling.Common.Review.CReviewRulePlanBuilder.BuildFine(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:343 |
| 13 | BuildSimple | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildSimple(Drilling.Common.Review.ST_REVIEW_PLAN, string) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:22 |
| 14 | BuildRough | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildRough(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE, Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:28 |
| 15 | BuildUnshiftedFine | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildUnshiftedFine(Drilling.Common.Review.ST_REVIEW_PLAN, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:269 |
| 16 | BuildEdge | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildEdge(Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:279 |
| 19 | new | resolved | Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ST_REVIEW_RULE_PLAN(Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:558 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(plan) |
| 8 | if | 조건에 따라 분기합니다: if (configuration.Rule == EN_REVIEW_CORRECTION_RULE.Fine && !configuration.IsZeroLineFollowUp) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildFine(plan, configuration) |
| 9 | return | 호출자에게 값 또는 제어를 반환합니다: return BuildFine(plan, configuration); |
| 11 | local-declaration | 지역 변수를 선언합니다: var targets = configuration.Rule switch { EN_REVIEW_CORRECTION_RULE.Simple => BuildSimple(plan, configuration.ReferenceShotKey), EN_REVIEW_CORRECTION_RULE.Rough => BuildRough(plan, configuration.RoughReference, configuration.Scope |
| 11 | switch-expression | 값별 결과식을 선택합니다: configuration.Rule switch { EN_REVIEW_CORRECTION_RULE.Simple => BuildSimple(plan, configuration.ReferenceShotKey), EN_REVIEW_CORRECTION_RULE.Rough => BuildRough(plan, configuration.RoughReference, configuration.Scope), EN_REVIEW_C |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: targets = configuration.Rule switch { EN_REVIEW_CORRECTION_RULE.Simple => BuildSimple(plan, configuration.ReferenceShotKey), EN_REVIEW_CORRECTION_RULE.Rough => BuildRough(plan, configuration.RoughReference, configuration.Scope), E |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSimple(plan, configuration.ReferenceShotKey) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildRough(plan, configuration.RoughReference, configuration.Scope) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildUnshiftedFine(plan, configuration.FineLineCount) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEdge(plan) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(configuration, targets) |
| 19 | return | 호출자에게 값 또는 제어를 반환합니다: return new(configuration, targets); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Build"]
 N0["L8 if"]
 M -->|포함| N0
 N1["L11 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSimple` · L22–26

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:22–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L22-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildSimple(Drilling.Common.Review.ST_REVIEW_PLAN, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L13-L13) | BuildSimple | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | TryGetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.Common.Review.CReviewRulePlanBuilder.TryGetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, string) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:477 |
| 24 | CReviewManager.NormalizeShotKey | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | CreateTarget | resolved | Drilling.Common.Review.ST_REVIEW_RULE_TARGET Drilling.Common.Review.CReviewRulePlanBuilder.CreateTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:470 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetPoint(plan, CReviewManager.NormalizeShotKey(key)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.NormalizeShotKey(key) |
| 24 | local-declaration | 지역 변수를 선언합니다: var point = TryGetPoint(plan, CReviewManager.NormalizeShotKey(key)); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: point = TryGetPoint(plan, CReviewManager.NormalizeShotKey(key)) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateTarget(point, "SIMPLE") |
| 25 | conditional-expression | 조건에 따라 결과식을 선택합니다: point is null &#124;&#124; point.HeadNo <= 0 ? [] : [CreateTarget(point, "SIMPLE")] |
| 25 | return | 호출자에게 값 또는 제어를 반환합니다: return point is null &#124;&#124; point.HeadNo <= 0 ? [] : [CreateTarget(point, "SIMPLE")]; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildRough` · L28–70

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:28–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L28-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildRough(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE, Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| reference | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE | None | False /  |
| scope | Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L14-L14) | BuildRough | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 32 | BuildRoughByHeadCell | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildRoughByHeadCell(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:72 |
| 35 | EnumerateCells(plan).ToArray | resolved | Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice>.ToArray<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice>() |
| 35 | EnumerateCells | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice> Drilling.Common.Review.CReviewRulePlanBuilder.EnumerateCells(Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:303 |
| 36 | new Dictionary<int, (double MinY, double MaxY)> | resolved | System.Collections.Generic.Dictionary<int, (double MinY, double MaxY)>.Dictionary() |
| 41 | UpdateHeadRange | resolved | void Drilling.Common.Review.CReviewRulePlanBuilder.UpdateHeadRange(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, System.Collections.Generic.IDictionary<int, (double MinY, double MaxY)>) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:226 |
| 41 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 44 | UpdateHeadRange | resolved | void Drilling.Common.Review.CReviewRulePlanBuilder.UpdateHeadRange(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, System.Collections.Generic.IDictionary<int, (double MinY, double MaxY)>) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:226 |
| 44 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 49 | headRanges.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, double> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<int, (double MinY, double MaxY)>>.ToDictionary<System.Collections.Generic.KeyValuePair<int, (double MinY, double MaxY)>, int, double>(System.Func<System.Collections.Generic.KeyValuePair<int, (double MinY, double MaxY)>, int>, System.Func<System.Collections.Generic.KeyValuePair<int, (double MinY, double MaxY)>, double>) |
| 49 | ResolveReferenceY | resolved | double Drilling.Common.Review.CReviewRulePlanBuilder.ResolveReferenceY((double MinY, double MaxY), Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:216 |
| 50 | new Dictionary<int, ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Dictionary() |
| 56 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 57 | IsExecutablePoint | resolved | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsExecutablePoint(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:278 |
| 57 | targetYByHead.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, double>.TryGetValue(int, out double) |
| 62 | selectedByHead.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.TryGetValue(int, out Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 62 | IsEarlierRoughPoint | resolved | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsEarlierRoughPoint(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:243 |
| 69 | selectedByHead.OrderBy(item => item.Key).Select(item => CreateTarget(item.Value, reference.ToString().ToUpperInvariant())).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_RULE_TARGET[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>.ToArray<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>() |
| 69 | selectedByHead.OrderBy(item => item.Key).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Select<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_RULE_TARGET>(System.Func<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_RULE_TARGET>) |
| 69 | selectedByHead.OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.OrderBy<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>(System.Func<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>) |
| 69 | CreateTarget | resolved | Drilling.Common.Review.ST_REVIEW_RULE_TARGET Drilling.Common.Review.CReviewRulePlanBuilder.CreateTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:470 |
| 69 | reference.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 69 | reference.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | if | 조건에 따라 분기합니다: if (scope == EN_REVIEW_CORRECTION_SCOPE.HeadCell) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildRoughByHeadCell(plan, reference) |
| 32 | return | 호출자에게 값 또는 제어를 반환합니다: return BuildRoughByHeadCell(plan, reference); |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateCells(plan).ToArray() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateCells(plan) |
| 35 | local-declaration | 지역 변수를 선언합니다: var cells = EnumerateCells(plan).ToArray(); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: cells = EnumerateCells(plan).ToArray() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, (double MinY, double MaxY)>() |
| 36 | local-declaration | 지역 변수를 선언합니다: var headRanges = new Dictionary<int, (double MinY, double MaxY)>(); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: headRanges = new Dictionary<int, (double MinY, double MaxY)>() |
| 37 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in cells) |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 39 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < cell.Columns; column++) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateHeadRange(GetPoint(plan, cell, 0, column), headRanges) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, 0, column) |
| 42 | if | 조건에 따라 분기합니다: if (cell.Rows > 1) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateHeadRange(GetPoint(plan, cell, cell.Rows - 1, column), headRanges) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, cell.Rows - 1, column) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headRanges.ToDictionary(item => item.Key, item => ResolveReferenceY(item.Value, reference)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveReferenceY(item.Value, reference) |
| 49 | local-declaration | 지역 변수를 선언합니다: var targetYByHead = headRanges.ToDictionary(item => item.Key, item => ResolveReferenceY(item.Value, reference)); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: targetYByHead = headRanges.ToDictionary(item => item.Key, item => ResolveReferenceY(item.Value, reference)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, ST_REVIEW_PLAN_POINT>() |
| 50 | local-declaration | 지역 변수를 선언합니다: var selectedByHead = new Dictionary<int, ST_REVIEW_PLAN_POINT>(); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: selectedByHead = new Dictionary<int, ST_REVIEW_PLAN_POINT>() |
| 51 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in cells) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: row = 0 |
| 53 | for | 초기화·조건·증감이 있는 반복입니다: for (var row = 0; row < cell.Rows; row++) |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 54 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < cell.Columns; column++) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, row, column) |
| 56 | local-declaration | 지역 변수를 선언합니다: var point = GetPoint(plan, cell, row, column); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: point = GetPoint(plan, cell, row, column) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsExecutablePoint(point) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetYByHead.TryGetValue(point.HeadNo, out var targetY) |
| 57 | if | 조건에 따라 분기합니다: if (!IsExecutablePoint(point) &#124;&#124; !targetYByHead.TryGetValue(point.HeadNo, out var targetY)) |
| 59 | continue | 다음 반복으로 진행합니다: continue; |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedByHead.TryGetValue(point.HeadNo, out var selected) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsEarlierRoughPoint(point, selected, targetY) |
| 62 | if | 조건에 따라 분기합니다: if (!selectedByHead.TryGetValue(point.HeadNo, out var selected) &#124;&#124; IsEarlierRoughPoint(point, selected, targetY)) |
| 64 | assignment | 값을 대상에 대입합니다: selectedByHead[point.HeadNo] = point |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedByHead.OrderBy(item => item.Key).Select(item => CreateTarget(item.Value, reference.ToString().ToUpperInvariant())).ToArray() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedByHead.OrderBy(item => item.Key).Select(item => CreateTarget(item.Value, reference.ToString().ToUpperInvariant())) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedByHead.OrderBy(item => item.Key) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateTarget(item.Value, reference.ToString().ToUpperInvariant()) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reference.ToString().ToUpperInvariant() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reference.ToString() |
| 69 | return | 호출자에게 값 또는 제어를 반환합니다: return selectedByHead.OrderBy(item => item.Key).Select(item => CreateTarget(item.Value, reference.ToString().ToUpperInvariant())).ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildRough"]
 N0["L30 if"]
 M -->|포함| N0
 N1["L37 foreach"]
 M -->|포함| N1
 N2["L39 for"]
 N1 -->|포함| N2
 N3["L42 if"]
 N2 -->|포함| N3
 N4["L51 foreach"]
 M -->|포함| N4
 N5["L53 for"]
 N4 -->|포함| N5
 N6["L54 for"]
 N5 -->|포함| N6
 N7["L57 if"]
 N6 -->|포함| N7
 N8["L62 if"]
 N6 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildRoughByHeadCell` · L72–136

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:72–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L72-L136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildRoughByHeadCell(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| reference | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L32-L32) | BuildRoughByHeadCell | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 77 | EnumerateCells(plan).ToArray | resolved | Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice>.ToArray<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice>() |
| 77 | EnumerateCells | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice> Drilling.Common.Review.CReviewRulePlanBuilder.EnumerateCells(Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:303 |
| 83 | new Dictionary<int, (double MinY, double MaxY)> | resolved | System.Collections.Generic.Dictionary<int, (double MinY, double MaxY)>.Dictionary() |
| 88 | UpdateHeadRange | resolved | void Drilling.Common.Review.CReviewRulePlanBuilder.UpdateHeadRange(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, System.Collections.Generic.IDictionary<int, (double MinY, double MaxY)>) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:226 |
| 88 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 91 | UpdateHeadRange | resolved | void Drilling.Common.Review.CReviewRulePlanBuilder.UpdateHeadRange(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, System.Collections.Generic.IDictionary<int, (double MinY, double MaxY)>) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:226 |
| 91 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 101 | ResolveRoughCellSelectionY | resolved | System.Collections.Generic.Dictionary<int, double> Drilling.Common.Review.CReviewRulePlanBuilder.ResolveRoughCellSelectionY(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice>, System.Collections.Generic.IReadOnlyDictionary<int, (double MinY, double MaxY)>, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:138 |
| 102 | new Dictionary<(int HeadNo, int CellNo), ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.Dictionary<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Dictionary() |
| 105 | TryGetCellYRange | resolved | bool Drilling.Common.Review.CReviewRulePlanBuilder.TryGetCellYRange(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, out double, out double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:189 |
| 112 | selectionYByHead.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, double>.TryGetValue(int, out double) |
| 120 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 121 | IsExecutablePoint | resolved | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsExecutablePoint(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:278 |
| 127 | selectedByHeadCell.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.TryGetValue((int HeadNo, int CellNo), out Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 127 | IsEarlierRoughPoint | resolved | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsEarlierRoughPoint(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:243 |
| 135 | selectedByHeadCell.Values.OrderBy(point => point.HeadNo).ThenBy(point => point.CellNo).Select(point => CreateTarget(point, $"{reference.ToString().ToUpperInvariant()} / HEAD + CELL")).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_RULE_TARGET[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>.ToArray<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>() |
| 135 | selectedByHeadCell.Values.OrderBy(point => point.HeadNo).ThenBy(point => point.CellNo).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_REVIEW_RULE_TARGET>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_REVIEW_RULE_TARGET>) |
| 135 | selectedByHeadCell.Values.OrderBy(point => point.HeadNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ThenBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 135 | selectedByHeadCell.Values.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.OrderBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 135 | CreateTarget | resolved | Drilling.Common.Review.ST_REVIEW_RULE_TARGET Drilling.Common.Review.CReviewRulePlanBuilder.CreateTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:470 |
| 135 | reference.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 135 | reference.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateCells(plan).ToArray() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateCells(plan) |
| 77 | local-declaration | 지역 변수를 선언합니다: var cells = EnumerateCells(plan).ToArray(); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: cells = EnumerateCells(plan).ToArray() |
| 78 | if | 조건에 따라 분기합니다: if (cells.Length == 0) |
| 80 | return | 호출자에게 값 또는 제어를 반환합니다: return[]; |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, (double MinY, double MaxY)>() |
| 83 | local-declaration | 지역 변수를 선언합니다: var headRanges = new Dictionary<int, (double MinY, double MaxY)>(); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: headRanges = new Dictionary<int, (double MinY, double MaxY)>() |
| 84 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in cells) |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 86 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < cell.Columns; column++) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateHeadRange(GetPoint(plan, cell, 0, column), headRanges) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, 0, column) |
| 89 | if | 조건에 따라 분기합니다: if (cell.Rows > 1) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateHeadRange(GetPoint(plan, cell, cell.Rows - 1, column), headRanges) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, cell.Rows - 1, column) |
| 96 | if | 조건에 따라 분기합니다: if (headRanges.Count == 0) |
| 98 | return | 호출자에게 값 또는 제어를 반환합니다: return[]; |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveRoughCellSelectionY(plan, cells, headRanges, reference) |
| 101 | local-declaration | 지역 변수를 선언합니다: var selectionYByHead = ResolveRoughCellSelectionY(plan, cells, headRanges, reference); |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: selectionYByHead = ResolveRoughCellSelectionY(plan, cells, headRanges, reference) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<(int HeadNo, int CellNo), ST_REVIEW_PLAN_POINT>() |
| 102 | local-declaration | 지역 변수를 선언합니다: var selectedByHeadCell = new Dictionary<(int HeadNo, int CellNo), ST_REVIEW_PLAN_POINT>(); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: selectedByHeadCell = new Dictionary<(int HeadNo, int CellNo), ST_REVIEW_PLAN_POINT>() |
| 103 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in cells) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetCellYRange(plan, cell, out var minimumCellY, out var maximumCellY) |
| 105 | if | 조건에 따라 분기합니다: if (!TryGetCellYRange(plan, cell, out var minimumCellY, out var maximumCellY)) |
| 107 | continue | 다음 반복으로 진행합니다: continue; |
| 110 | foreach | 컬렉션 요소를 순회합니다: foreach (var headNo in headRanges.Keys) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectionYByHead.TryGetValue(headNo, out var selectionY) |
| 112 | if | 조건에 따라 분기합니다: if (!selectionYByHead.TryGetValue(headNo, out var selectionY) &#124;&#124; selectionY < minimumCellY - 0.000001 &#124;&#124; selectionY > maximumCellY + 0.000001) |
| 114 | continue | 다음 반복으로 진행합니다: continue; |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: row = 0 |
| 117 | for | 초기화·조건·증감이 있는 반복입니다: for (var row = 0; row < cell.Rows; row++) |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 118 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < cell.Columns; column++) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, row, column) |
| 120 | local-declaration | 지역 변수를 선언합니다: var point = GetPoint(plan, cell, row, column); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: point = GetPoint(plan, cell, row, column) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsExecutablePoint(point) |
| 121 | if | 조건에 따라 분기합니다: if (point.HeadNo != headNo &#124;&#124; !IsExecutablePoint(point)) |
| 123 | continue | 다음 반복으로 진행합니다: continue; |
| 126 | local-declaration | 지역 변수를 선언합니다: var key = (headNo, point.CellNo); |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: key = (headNo, point.CellNo) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedByHeadCell.TryGetValue(key, out var selected) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsEarlierRoughPoint(point, selected, selectionY) |
| 127 | if | 조건에 따라 분기합니다: if (!selectedByHeadCell.TryGetValue(key, out var selected) &#124;&#124; IsEarlierRoughPoint(point, selected, selectionY)) |
| 129 | assignment | 값을 대상에 대입합니다: selectedByHeadCell[key] = point |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedByHeadCell.Values.OrderBy(point => point.HeadNo).ThenBy(point => point.CellNo).Select(point => CreateTarget(point, $"{reference.ToString().ToUpperInvariant()} / HEAD + CELL")).ToArray() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedByHeadCell.Values.OrderBy(point => point.HeadNo).ThenBy(point => point.CellNo).Select(point => CreateTarget(point, $"{reference.ToString().ToUpperInvariant()} / HEAD + CELL")) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedByHeadCell.Values.OrderBy(point => point.HeadNo).ThenBy(point => point.CellNo) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedByHeadCell.Values.OrderBy(point => point.HeadNo) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateTarget(point, $"{reference.ToString().ToUpperInvariant()} / HEAD + CELL") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reference.ToString().ToUpperInvariant() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reference.ToString() |
| 135 | return | 호출자에게 값 또는 제어를 반환합니다: return selectedByHeadCell.Values.OrderBy(point => point.HeadNo).ThenBy(point => point.CellNo).Select(point => CreateTarget(point, $"{reference.ToString().ToUpperInvariant()} / HEAD + CELL")).ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildRoughByHeadCell"]
 N0["L78 if"]
 M -->|포함| N0
 N1["L84 foreach"]
 M -->|포함| N1
 N2["L86 for"]
 N1 -->|포함| N2
 N3["L89 if"]
 N2 -->|포함| N3
 N4["L96 if"]
 M -->|포함| N4
 N5["L103 foreach"]
 M -->|포함| N5
 N6["L105 if"]
 N5 -->|포함| N6
 N7["L110 foreach"]
 N5 -->|포함| N7
 N8["L112 if"]
 N7 -->|포함| N8
 N9["L117 for"]
 N7 -->|포함| N9
 N10["L118 for"]
 N9 -->|포함| N10
 N11["L121 if"]
 N10 -->|포함| N11
 N12["L127 if"]
 N10 -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveRoughCellSelectionY` · L138–169

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:138–169](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L138-L169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, double> Drilling.Common.Review.CReviewRulePlanBuilder.ResolveRoughCellSelectionY(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice>, System.Collections.Generic.IReadOnlyDictionary<int, (double MinY, double MaxY)>, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, double> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| cells | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice> | None | False /  |
| headRanges | System.Collections.Generic.IReadOnlyDictionary<int, (double MinY, double MaxY)> | None | False /  |
| reference | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L101-L101) | ResolveRoughCellSelectionY | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 140 | new Dictionary<int, double> | resolved | System.Collections.Generic.Dictionary<int, double>.Dictionary() |
| 143 | ResolveReferenceY | resolved | double Drilling.Common.Review.CReviewRulePlanBuilder.ResolveReferenceY((double MinY, double MaxY), Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:216 |
| 148 | TryGetCellYRange | resolved | bool Drilling.Common.Review.CReviewRulePlanBuilder.TryGetCellYRange(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, out double, out double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:189 |
| 148 | CellContainsHead | resolved | bool Drilling.Common.Review.CReviewRulePlanBuilder.CellContainsHead(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:171 |
| 153 | DistanceToRange | resolved | double Drilling.Common.Review.CReviewRulePlanBuilder.DistanceToRange(double, double, double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:446 |
| 154 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 155 | Math.Abs | resolved | double System.Math.Abs(double) |
| 155 | PreferRoughCellSelectionY | resolved | bool Drilling.Common.Review.CReviewRulePlanBuilder.PreferRoughCellSelectionY(double, double, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, double>() |
| 140 | local-declaration | 지역 변수를 선언합니다: var selectionYByHead = new Dictionary<int, double>(); |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: selectionYByHead = new Dictionary<int, double>() |
| 141 | foreach | 컬렉션 요소를 순회합니다: foreach (var headRange in headRanges) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveReferenceY(headRange.Value, reference) |
| 143 | local-declaration | 지역 변수를 선언합니다: var targetY = ResolveReferenceY(headRange.Value, reference); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: targetY = ResolveReferenceY(headRange.Value, reference) |
| 144 | local-declaration | 지역 변수를 선언합니다: var bestDistance = double.MaxValue; |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: bestDistance = double.MaxValue |
| 145 | local-declaration | 지역 변수를 선언합니다: var selectedY = targetY; |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: selectedY = targetY |
| 146 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in cells) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetCellYRange(plan, cell, out var minimumCellY, out var maximumCellY) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellContainsHead(plan, cell, headRange.Key) |
| 148 | if | 조건에 따라 분기합니다: if (!TryGetCellYRange(plan, cell, out var minimumCellY, out var maximumCellY) &#124;&#124; !CellContainsHead(plan, cell, headRange.Key)) |
| 150 | continue | 다음 반복으로 진행합니다: continue; |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DistanceToRange(targetY, minimumCellY, maximumCellY) |
| 153 | local-declaration | 지역 변수를 선언합니다: var distance = DistanceToRange(targetY, minimumCellY, maximumCellY); |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: distance = DistanceToRange(targetY, minimumCellY, maximumCellY) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(targetY, minimumCellY, maximumCellY) |
| 154 | local-declaration | 지역 변수를 선언합니다: var candidateY = Math.Clamp(targetY, minimumCellY, maximumCellY); |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: candidateY = Math.Clamp(targetY, minimumCellY, maximumCellY) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(distance - bestDistance) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PreferRoughCellSelectionY(candidateY, selectedY, reference) |
| 155 | if | 조건에 따라 분기합니다: if (distance < bestDistance - 0.000001 &#124;&#124; Math.Abs(distance - bestDistance) <= 0.000001 && PreferRoughCellSelectionY(candidateY, selectedY, reference)) |
| 157 | assignment | 값을 대상에 대입합니다: bestDistance = distance |
| 158 | assignment | 값을 대상에 대입합니다: selectedY = candidateY |
| 162 | if | 조건에 따라 분기합니다: if (bestDistance < double.MaxValue) |
| 164 | assignment | 값을 대상에 대입합니다: selectionYByHead[headRange.Key] = selectedY |
| 168 | return | 호출자에게 값 또는 제어를 반환합니다: return selectionYByHead; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveRoughCellSelectionY"]
 N0["L141 foreach"]
 M -->|포함| N0
 N1["L146 foreach"]
 N0 -->|포함| N1
 N2["L148 if"]
 N1 -->|포함| N2
 N3["L155 if"]
 N1 -->|포함| N3
 N4["L162 if"]
 N0 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellContainsHead` · L171–182

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:171–182](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L171-L182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.CReviewRulePlanBuilder.CellContainsHead(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| cell | Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L148-L148) | CellContainsHead | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 175 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 175 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 173 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 173 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < cell.Columns; column++) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, 0, column) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, cell.Rows - 1, column) |
| 175 | if | 조건에 따라 분기합니다: if (GetPoint(plan, cell, 0, column).HeadNo == headNo &#124;&#124; cell.Rows > 1 && GetPoint(plan, cell, cell.Rows - 1, column).HeadNo == headNo) |
| 177 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 181 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CellContainsHead"]
 N0["L173 for"]
 M -->|포함| N0
 N1["L175 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PreferRoughCellSelectionY` · L184–187

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:184–187](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L184-L187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.CReviewRulePlanBuilder.PreferRoughCellSelectionY(double, double, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| candidateY | double | None | False /  |
| selectedY | double | None | False /  |
| reference | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L155-L155) | PreferRoughCellSelectionY | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 186 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference == EN_REVIEW_REFERENCE_LINE.Last ? candidateY > selectedY : candidateY < selectedY |
| 186 | return | 호출자에게 값 또는 제어를 반환합니다: return reference == EN_REVIEW_REFERENCE_LINE.Last ? candidateY > selectedY : candidateY < selectedY; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetCellYRange` · L189–214

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:189–214](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L189-L214)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.CReviewRulePlanBuilder.TryGetCellYRange(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, out double, out double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| cell | Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice | None | False /  |
| minimumY | double | Out | False /  |
| maximumY | double | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L105-L105) | TryGetCellYRange | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L148-L148) | TryGetCellYRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 195 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 196 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 198 | Math.Min | resolved | double System.Math.Min(double, double) |
| 199 | Math.Max | resolved | double System.Math.Max(double, double) |
| 204 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 205 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 207 | Math.Min | resolved | double System.Math.Min(double, double) |
| 208 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 191 | assignment | 값을 대상에 대입합니다: minimumY = double.MaxValue |
| 192 | assignment | 값을 대상에 대입합니다: maximumY = double.MinValue |
| 193 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 193 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < cell.Columns; column++) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, 0, column) |
| 195 | local-declaration | 지역 변수를 선언합니다: var firstPoint = GetPoint(plan, cell, 0, column); |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: firstPoint = GetPoint(plan, cell, 0, column) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(firstPoint.DesignY) |
| 196 | if | 조건에 따라 분기합니다: if (double.IsFinite(firstPoint.DesignY)) |
| 198 | assignment | 값을 대상에 대입합니다: minimumY = Math.Min(minimumY, firstPoint.DesignY) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(minimumY, firstPoint.DesignY) |
| 199 | assignment | 값을 대상에 대입합니다: maximumY = Math.Max(maximumY, firstPoint.DesignY) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(maximumY, firstPoint.DesignY) |
| 202 | if | 조건에 따라 분기합니다: if (cell.Rows > 1) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, cell.Rows - 1, column) |
| 204 | local-declaration | 지역 변수를 선언합니다: var lastPoint = GetPoint(plan, cell, cell.Rows - 1, column); |
| 204 | variable-initializer | 변수의 초기값을 지정합니다: lastPoint = GetPoint(plan, cell, cell.Rows - 1, column) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(lastPoint.DesignY) |
| 205 | if | 조건에 따라 분기합니다: if (double.IsFinite(lastPoint.DesignY)) |
| 207 | assignment | 값을 대상에 대입합니다: minimumY = Math.Min(minimumY, lastPoint.DesignY) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(minimumY, lastPoint.DesignY) |
| 208 | assignment | 값을 대상에 대입합니다: maximumY = Math.Max(maximumY, lastPoint.DesignY) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(maximumY, lastPoint.DesignY) |
| 213 | return | 호출자에게 값 또는 제어를 반환합니다: return minimumY <= maximumY; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetCellYRange"]
 N0["L193 for"]
 M -->|포함| N0
 N1["L196 if"]
 N0 -->|포함| N1
 N2["L202 if"]
 N0 -->|포함| N2
 N3["L205 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveReferenceY` · L216–224

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:216–224](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L216-L224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Review.CReviewRulePlanBuilder.ResolveReferenceY((double MinY, double MaxY), Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| range | (double MinY, double MaxY) | None | False /  |
| reference | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L49-L49) | ResolveReferenceY | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L143-L143) | ResolveReferenceY | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 218 | return | 호출자에게 값 또는 제어를 반환합니다: return reference switch { EN_REVIEW_REFERENCE_LINE.Last => range.MaxY, EN_REVIEW_REFERENCE_LINE.Center => (range.MinY + range.MaxY) / 2.0, _ => range.MinY }; |
| 218 | switch-expression | 값별 결과식을 선택합니다: reference switch { EN_REVIEW_REFERENCE_LINE.Last => range.MaxY, EN_REVIEW_REFERENCE_LINE.Center => (range.MinY + range.MaxY) / 2.0, _ => range.MinY } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveReferenceY"]
 N0["L218 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateHeadRange` · L226–241

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:226–241](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L226-L241)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.CReviewRulePlanBuilder.UpdateHeadRange(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, System.Collections.Generic.IDictionary<int, (double MinY, double MaxY)>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |
| headRanges | System.Collections.Generic.IDictionary<int, (double MinY, double MaxY)> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L41-L41) | UpdateHeadRange | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L44-L44) | UpdateHeadRange | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L88-L88) | UpdateHeadRange | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L91-L91) | UpdateHeadRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 228 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 228 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 233 | headRanges.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IDictionary<int, (double MinY, double MaxY)>.TryGetValue(int, out (double MinY, double MaxY)) |
| 235 | Math.Min | resolved | double System.Math.Min(double, double) |
| 235 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignX) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignY) |
| 228 | if | 조건에 따라 분기합니다: if (point.HeadNo <= 0 &#124;&#124; !double.IsFinite(point.DesignX) &#124;&#124; !double.IsFinite(point.DesignY)) |
| 230 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headRanges.TryGetValue(point.HeadNo, out var range) |
| 233 | if | 조건에 따라 분기합니다: if (headRanges.TryGetValue(point.HeadNo, out var range)) |
| 235 | assignment | 값을 대상에 대입합니다: headRanges[point.HeadNo] = (Math.Min(range.MinY, point.DesignY), Math.Max(range.MaxY, point.DesignY)) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(range.MinY, point.DesignY) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(range.MaxY, point.DesignY) |
| 237 | else | 앞 조건이 거짓인 경로입니다: else |
| 239 | assignment | 값을 대상에 대입합니다: headRanges[point.HeadNo] = (point.DesignY, point.DesignY) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateHeadRange"]
 N0["L228 if"]
 M -->|포함| N0
 N1["L233 if"]
 M -->|포함| N1
 N2["L237 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsEarlierRoughPoint` · L243–267

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:243–267](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L243-L267)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsEarlierRoughPoint(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| candidate | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |
| selected | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |
| targetY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L62-L62) | IsEarlierRoughPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L127-L127) | IsEarlierRoughPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 245 | Math.Abs | resolved | double System.Math.Abs(double) |
| 246 | Math.Abs | resolved | double System.Math.Abs(double) |
| 247 | candidateDistance.CompareTo | resolved | int double.CompareTo(double) |
| 253 | candidate.DesignY.CompareTo | resolved | int double.CompareTo(double) |
| 259 | candidate.DesignX.CompareTo | resolved | int double.CompareTo(double) |
| 265 | candidate.CellNo.CompareTo | resolved | int int.CompareTo(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(candidate.DesignY - targetY) |
| 245 | local-declaration | 지역 변수를 선언합니다: var candidateDistance = Math.Abs(candidate.DesignY - targetY); |
| 245 | variable-initializer | 변수의 초기값을 지정합니다: candidateDistance = Math.Abs(candidate.DesignY - targetY) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(selected.DesignY - targetY) |
| 246 | local-declaration | 지역 변수를 선언합니다: var selectedDistance = Math.Abs(selected.DesignY - targetY); |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: selectedDistance = Math.Abs(selected.DesignY - targetY) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidateDistance.CompareTo(selectedDistance) |
| 247 | local-declaration | 지역 변수를 선언합니다: var distanceComparison = candidateDistance.CompareTo(selectedDistance); |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: distanceComparison = candidateDistance.CompareTo(selectedDistance) |
| 248 | if | 조건에 따라 분기합니다: if (distanceComparison != 0) |
| 250 | return | 호출자에게 값 또는 제어를 반환합니다: return distanceComparison < 0; |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.DesignY.CompareTo(selected.DesignY) |
| 253 | local-declaration | 지역 변수를 선언합니다: var yComparison = candidate.DesignY.CompareTo(selected.DesignY); |
| 253 | variable-initializer | 변수의 초기값을 지정합니다: yComparison = candidate.DesignY.CompareTo(selected.DesignY) |
| 254 | if | 조건에 따라 분기합니다: if (yComparison != 0) |
| 256 | return | 호출자에게 값 또는 제어를 반환합니다: return yComparison < 0; |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.DesignX.CompareTo(selected.DesignX) |
| 259 | local-declaration | 지역 변수를 선언합니다: var xComparison = candidate.DesignX.CompareTo(selected.DesignX); |
| 259 | variable-initializer | 변수의 초기값을 지정합니다: xComparison = candidate.DesignX.CompareTo(selected.DesignX) |
| 260 | if | 조건에 따라 분기합니다: if (xComparison != 0) |
| 262 | return | 호출자에게 값 또는 제어를 반환합니다: return xComparison < 0; |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidate.CellNo.CompareTo(selected.CellNo) |
| 265 | local-declaration | 지역 변수를 선언합니다: var cellComparison = candidate.CellNo.CompareTo(selected.CellNo); |
| 265 | variable-initializer | 변수의 초기값을 지정합니다: cellComparison = candidate.CellNo.CompareTo(selected.CellNo) |
| 266 | conditional-expression | 조건에 따라 결과식을 선택합니다: cellComparison != 0 ? cellComparison < 0 : candidate.ShotNo < selected.ShotNo |
| 266 | return | 호출자에게 값 또는 제어를 반환합니다: return cellComparison != 0 ? cellComparison < 0 : candidate.ShotNo < selected.ShotNo; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsEarlierRoughPoint"]
 N0["L248 if"]
 M -->|포함| N0
 N1["L254 if"]
 M -->|포함| N1
 N2["L260 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildUnshiftedFine` · L269–276

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:269–276](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L269-L276)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildUnshiftedFine(Drilling.Common.Review.ST_REVIEW_PLAN, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| lineCount | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L15-L15) | BuildUnshiftedFine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 271 | plan.Points.Where(point => point.CellNo > 0 && point.HeadNo > 0 && double.IsFinite(point.DesignY)).GroupBy(point => point.CellNo).OrderBy(cell => cell.Key).SelectMany(cell => { var rows = cell.GroupBy(point => CoordinateKey(point.DesignY)).OrderBy(row => row.Key).ToArray(); return FineCellRows(rows, lineCount, rows[0].Key, rows[^1].Key).SelectMany(… | resolved | Drilling.Common.Review.ST_REVIEW_RULE_TARGET[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>.ToArray<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>() |
| 271 | plan.Points.Where(point => point.CellNo > 0 && point.HeadNo > 0 && double.IsFinite(point.DesignY)).GroupBy(point => point.CellNo).OrderBy(cell => cell.Key).SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.SelectMany<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_RULE_TARGET>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>>) |
| 271 | plan.Points.Where(point => point.CellNo > 0 && point.HeadNo > 0 && double.IsFinite(point.DesignY)).GroupBy(point => point.CellNo).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.OrderBy<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>) |
| 271 | plan.Points.Where(point => point.CellNo > 0 && point.HeadNo > 0 && double.IsFinite(point.DesignY)).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GroupBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 271 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 271 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 273 | cell.GroupBy(point => CoordinateKey(point.DesignY)).OrderBy(row => row.Key).ToArray | resolved | System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.ToArray<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>() |
| 273 | cell.GroupBy(point => CoordinateKey(point.DesignY)).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.OrderBy<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double>(System.Func<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double>) |
| 273 | cell.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GroupBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double>) |
| 273 | CoordinateKey | resolved | double Drilling.Common.Review.CReviewRulePlanBuilder.CoordinateKey(double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:485 |
| 274 | FineCellRows(rows, lineCount, rows[0].Key, rows[^1].Key).SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.SelectMany<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_RULE_TARGET>(System.Func<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>>) |
| 274 | FineCellRows | resolved | System.Collections.Generic.IReadOnlyList<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> Drilling.Common.Review.CReviewRulePlanBuilder.FineCellRows(System.Collections.Generic.IReadOnlyList<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>, int, double, double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:457 |
| 274 | row.OrderBy(point => point.DesignX).ThenBy(point => point.HeadNo).ThenBy(point => point.ShotNo).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_REVIEW_RULE_TARGET>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_REVIEW_RULE_TARGET>) |
| 274 | row.OrderBy(point => point.DesignX).ThenBy(point => point.HeadNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ThenBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 274 | row.OrderBy(point => point.DesignX).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ThenBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 274 | row.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.OrderBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double>) |
| 274 | CreateTarget | resolved | Drilling.Common.Review.ST_REVIEW_RULE_TARGET Drilling.Common.Review.CReviewRulePlanBuilder.CreateTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:470 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0 && point.HeadNo > 0 && double.IsFinite(point.DesignY)).GroupBy(point => point.CellNo).OrderBy(cell => cell.Key) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0 && point.HeadNo > 0 && double.IsFinite(point.DesignY)).GroupBy(point => point.CellNo) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0 && point.HeadNo > 0 && double.IsFinite(point.DesignY)) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignY) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0 && point.HeadNo > 0 && double.IsFinite(point.DesignY)).GroupBy(point => point.CellNo).OrderBy(cell => cell.Key).SelectMany(cell => { var rows = cell.GroupBy(point => Coordinate… |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0 && point.HeadNo > 0 && double.IsFinite(point.DesignY)).GroupBy(point => point.CellNo).OrderBy(cell => cell.Key).SelectMany(cell => { var rows = cell.GroupBy(point => Coordinate… |
| 271 | return | 호출자에게 값 또는 제어를 반환합니다: return plan.Points.Where(point => point.CellNo > 0 && point.HeadNo > 0 && double.IsFinite(point.DesignY)).GroupBy(point => point.CellNo).OrderBy(cell => cell.Key).SelectMany(cell => { var rows = cell.GroupBy(point => CoordinateKey |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.GroupBy(point => CoordinateKey(point.DesignY)).OrderBy(row => row.Key).ToArray() |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.GroupBy(point => CoordinateKey(point.DesignY)).OrderBy(row => row.Key) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.GroupBy(point => CoordinateKey(point.DesignY)) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CoordinateKey(point.DesignY) |
| 273 | local-declaration | 지역 변수를 선언합니다: var rows = cell.GroupBy(point => CoordinateKey(point.DesignY)).OrderBy(row => row.Key).ToArray(); |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: rows = cell.GroupBy(point => CoordinateKey(point.DesignY)).OrderBy(row => row.Key).ToArray() |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FineCellRows(rows, lineCount, rows[0].Key, rows[^1].Key).SelectMany((row, lineIndex) => row.OrderBy(point => point.DesignX).ThenBy(point => point.HeadNo).ThenBy(point => point.ShotNo).Select(point => CreateTarget(point, … |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FineCellRows(rows, lineCount, rows[0].Key, rows[^1].Key) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.OrderBy(point => point.DesignX).ThenBy(point => point.HeadNo).ThenBy(point => point.ShotNo).Select(point => CreateTarget(point, $"CELL {cell.Key:00} LINE {lineIndex + 1}")) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.OrderBy(point => point.DesignX).ThenBy(point => point.HeadNo).ThenBy(point => point.ShotNo) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.OrderBy(point => point.DesignX).ThenBy(point => point.HeadNo) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.OrderBy(point => point.DesignX) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateTarget(point, $"CELL {cell.Key:00} LINE {lineIndex + 1}") |
| 274 | return | 호출자에게 값 또는 제어를 반환합니다: return FineCellRows(rows, lineCount, rows[0].Key, rows[^1].Key).SelectMany((row, lineIndex) => row.OrderBy(point => point.DesignX).ThenBy(point => point.HeadNo).ThenBy(point => point.ShotNo).Select(point => CreateTarget(point, $"C |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsExecutablePoint` · L278–278

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L278-L278)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsExecutablePoint(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L57-L57) | IsExecutablePoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L121-L121) | IsExecutablePoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L362-L362) | IsExecutablePoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 278 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 278 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 278 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(point.ExclusionReason) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignX) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignY) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildEdge` · L279–301

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:279–301](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L279-L301)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> Drilling.Common.Review.CReviewRulePlanBuilder.BuildEdge(Drilling.Common.Review.ST_REVIEW_PLAN) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L16-L16) | BuildEdge | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 281 | new List<ST_REVIEW_RULE_TARGET> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>.List() |
| 282 | EnumerateCells | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice> Drilling.Common.Review.CReviewRulePlanBuilder.EnumerateCells(Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:303 |
| 292 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 295 | targets.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>.Add(Drilling.Common.Review.ST_REVIEW_RULE_TARGET) |
| 295 | CreateTarget | resolved | Drilling.Common.Review.ST_REVIEW_RULE_TARGET Drilling.Common.Review.CReviewRulePlanBuilder.CreateTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:470 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_RULE_TARGET>() |
| 281 | local-declaration | 지역 변수를 선언합니다: var targets = new List<ST_REVIEW_RULE_TARGET>(); |
| 281 | variable-initializer | 변수의 초기값을 지정합니다: targets = new List<ST_REVIEW_RULE_TARGET>() |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateCells(plan) |
| 282 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in EnumerateCells(plan)) |
| 284 | variable-initializer | 변수의 초기값을 지정합니다: row = 1 |
| 284 | for | 초기화·조건·증감이 있는 반복입니다: for (var row = 1; row <= cell.Rows; row++) |
| 285 | variable-initializer | 변수의 초기값을 지정합니다: column = 1 |
| 285 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 1; column <= cell.Columns; column++) |
| 287 | if | 조건에 따라 분기합니다: if (row != 1 && row != cell.Rows && column != 1 && column != cell.Columns) |
| 289 | continue | 다음 반복으로 진행합니다: continue; |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, row - 1, column - 1) |
| 292 | local-declaration | 지역 변수를 선언합니다: var point = GetPoint(plan, cell, row - 1, column - 1); |
| 292 | variable-initializer | 변수의 초기값을 지정합니다: point = GetPoint(plan, cell, row - 1, column - 1) |
| 293 | if | 조건에 따라 분기합니다: if (point.HeadNo > 0) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Add(CreateTarget(point, "EDGE")) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateTarget(point, "EDGE") |
| 300 | return | 호출자에게 값 또는 제어를 반환합니다: return targets; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildEdge"]
 N0["L282 foreach"]
 M -->|포함| N0
 N1["L284 for"]
 N0 -->|포함| N1
 N2["L285 for"]
 N1 -->|포함| N2
 N3["L287 if"]
 N2 -->|포함| N3
 N4["L293 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnumerateCells` · L303–341

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:303–341](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L303-L341)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice> Drilling.Common.Review.CReviewRulePlanBuilder.EnumerateCells(Drilling.Common.Review.ST_REVIEW_PLAN) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L35-L35) | EnumerateCells | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L77-L77) | EnumerateCells | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:282–282](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L282-L282) | EnumerateCells | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:427–427](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L427-L427) | EnumerateCells | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 309 | cellSource.GetCellRange | resolved · 동적 구현 선택 가능 | Drilling.Common.Review.ST_REVIEW_CELL_POINT_RANGE Drilling.Common.Review.IReviewCellPointSource.GetCellRange(int) · Drilling.Common/Review/CReviewManager.cs:4007 |
| 315 | new | resolved | Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice.CellSlice(int, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>?) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:486 |
| 315 | Math.Max | resolved | int System.Math.Max(int, int) |
| 315 | Math.Max | resolved | int System.Math.Max(int, int) |
| 321 | plan.Points.Where(point => point.CellNo > 0).GroupBy(point => point.CellNo).OrderBy(group => group.Key).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT[]> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Select<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_PLAN_POINT[]>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_PLAN_POINT[]>) |
| 321 | plan.Points.Where(point => point.CellNo > 0).GroupBy(point => point.CellNo).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.OrderBy<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>) |
| 321 | plan.Points.Where(point => point.CellNo > 0).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GroupBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 321 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 321 | group.OrderBy(point => point.ShotNo).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 321 | group.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.OrderBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 329 | Math.Max | resolved | int System.Math.Max(int, int) |
| 330 | Math.Max | resolved | int System.Math.Max(int, int) |
| 330 | Math.Min | resolved | int System.Math.Min(int, int) |
| 331 | Math.Min | resolved | int System.Math.Min(int, int) |
| 339 | new CellSlice | resolved | Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice.CellSlice(int, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>?) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:486 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 305 | if | 조건에 따라 분기합니다: if (plan.Points is IReviewCellPointSource cellSource) |
| 307 | variable-initializer | 변수의 초기값을 지정합니다: cellIndex = 0 |
| 307 | for | 초기화·조건·증감이 있는 반복입니다: for (var cellIndex = 0; cellIndex < cellSource.PatternCellCount; cellIndex++) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellSource.GetCellRange(cellIndex) |
| 309 | local-declaration | 지역 변수를 선언합니다: var range = cellSource.GetCellRange(cellIndex); |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: range = cellSource.GetCellRange(cellIndex) |
| 310 | if | 조건에 따라 분기합니다: if (range.PointCount <= 0) |
| 312 | continue | 다음 반복으로 진행합니다: continue; |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(range.StartIndex, Math.Max(1, range.ColumnCount), Math.Max(1, range.RowCount)) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, range.ColumnCount) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, range.RowCount) |
| 315 | yield | 열거값/종료를 전달합니다: yield return new(range.StartIndex, Math.Max(1, range.ColumnCount), Math.Max(1, range.RowCount)); |
| 318 | yield | 열거값/종료를 전달합니다: yield break; |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0).GroupBy(point => point.CellNo).OrderBy(group => group.Key).Select(group => group.OrderBy(point => point.ShotNo).ToArray()) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0).GroupBy(point => point.CellNo).OrderBy(group => group.Key) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0).GroupBy(point => point.CellNo) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.OrderBy(point => point.ShotNo).ToArray() |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.OrderBy(point => point.ShotNo) |
| 321 | foreach | 컬렉션 요소를 순회합니다: foreach (var cellPoints in plan.Points.Where(point => point.CellNo > 0).GroupBy(point => point.CellNo).OrderBy(group => group.Key).Select(group => group.OrderBy(point => point.ShotNo).ToArray())) |
| 323 | if | 조건에 따라 분기합니다: if (cellPoints.Length == 0) |
| 325 | continue | 다음 반복으로 진행합니다: continue; |
| 328 | local-declaration | 지역 변수를 선언합니다: var first = cellPoints[0]; |
| 328 | variable-initializer | 변수의 초기값을 지정합니다: first = cellPoints[0] |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, first.PixelCountX) |
| 329 | local-declaration | 지역 변수를 선언합니다: var columns = Math.Max(1, first.PixelCountX); |
| 329 | variable-initializer | 변수의 초기값을 지정합니다: columns = Math.Max(1, first.PixelCountX) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, Math.Min(first.PixelCountY, cellPoints.Length / columns)) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(first.PixelCountY, cellPoints.Length / columns) |
| 330 | local-declaration | 지역 변수를 선언합니다: var rows = Math.Max(1, Math.Min(first.PixelCountY, cellPoints.Length / columns)); |
| 330 | variable-initializer | 변수의 초기값을 지정합니다: rows = Math.Max(1, Math.Min(first.PixelCountY, cellPoints.Length / columns)) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(cellPoints.Length, rows * columns) |
| 331 | local-declaration | 지역 변수를 선언합니다: var usableCount = Math.Min(cellPoints.Length, rows * columns); |
| 331 | variable-initializer | 변수의 초기값을 지정합니다: usableCount = Math.Min(cellPoints.Length, rows * columns) |
| 332 | if | 조건에 따라 분기합니다: if (usableCount <= 0) |
| 334 | continue | 다음 반복으로 진행합니다: continue; |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CellSlice(0, columns, rows, cellPoints[..usableCount]) |
| 339 | yield | 열거값/종료를 전달합니다: yield return new CellSlice(0, columns, rows, cellPoints[..usableCount]); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnumerateCells"]
 N0["L305 if"]
 M -->|포함| N0
 N1["L307 for"]
 N0 -->|포함| N1
 N2["L310 if"]
 N1 -->|포함| N2
 N3["L321 foreach"]
 M -->|포함| N3
 N4["L323 if"]
 N3 -->|포함| N4
 N5["L332 if"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildFine` · L343–421

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:343–421](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L343-L421)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_RULE_PLAN Drilling.Common.Review.CReviewRulePlanBuilder.BuildFine(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_RULE_PLAN |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| configuration | Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L9-L9) | BuildFine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 345 | new List<ST_REVIEW_RULE_TARGET> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>.List() |
| 346 | EnumerateFineCells | resolved | System.Collections.Generic.IEnumerable<(int CellNo, double[] Y, System.Func<int, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> GetRow)> Drilling.Common.Review.CReviewRulePlanBuilder.EnumerateFineCells(Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:423 |
| 349 | Enumerable.Range(0, y.Length).OrderBy(row => y[row]).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 349 | Enumerable.Range(0, y.Length).OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, double>(System.Func<int, double>) |
| 349 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 350 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 369 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 370 | indices.Where(IsClean).Take(count).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 370 | indices.Where(IsClean).Take | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Take<int>(int) |
| 370 | indices.Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 374 | new | resolved | Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ST_REVIEW_RULE_PLAN(Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:558 |
| 404 | Closest | resolved | int Closest(int, int, double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:383 |
| 408 | indices.Reverse().First | resolved | int System.Collections.Generic.IEnumerable<int>.First<int>(System.Func<int, bool>) |
| 408 | indices.Reverse | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Reverse<int>() |
| 409 | SelectInterior | resolved | void SelectInterior(int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:388 |
| 413 | getRow | resolved · 동적 구현 선택 가능 | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Func<int, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Invoke(int) |
| 415 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 415 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 416 | selected.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>.Add(Drilling.Common.Review.ST_REVIEW_RULE_TARGET) |
| 416 | CreateTarget | resolved | Drilling.Common.Review.ST_REVIEW_RULE_TARGET Drilling.Common.Review.CReviewRulePlanBuilder.CreateTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:470 |
| 420 | new | resolved | Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ST_REVIEW_RULE_PLAN(Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:558 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_RULE_TARGET>() |
| 345 | local-declaration | 지역 변수를 선언합니다: var selected = new List<ST_REVIEW_RULE_TARGET>(); |
| 345 | variable-initializer | 변수의 초기값을 지정합니다: selected = new List<ST_REVIEW_RULE_TARGET>() |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateFineCells(plan) |
| 346 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in EnumerateFineCells(plan)) |
| 348 | assignment | 값을 대상에 대입합니다: var (cellNo, y, getRow) = cell |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, y.Length).OrderBy(row => y[row]).ToArray() |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, y.Length).OrderBy(row => y[row]) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, y.Length) |
| 349 | local-declaration | 지역 변수를 선언합니다: var rows = Enumerable.Range(0, y.Length).OrderBy(row => y[row]).ToArray(); |
| 349 | variable-initializer | 변수의 초기값을 지정합니다: rows = Enumerable.Range(0, y.Length).OrderBy(row => y[row]).ToArray() |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(configuration.FineLineCount, 1, 7) |
| 350 | local-declaration | 지역 변수를 선언합니다: var count = Math.Clamp(configuration.FineLineCount, 1, 7); |
| 350 | variable-initializer | 변수의 초기값을 지정합니다: count = Math.Clamp(configuration.FineLineCount, 1, 7) |
| 351 | local-declaration | 지역 변수를 선언합니다: var clean = new bool?[rows.Length]; |
| 351 | variable-initializer | 변수의 초기값을 지정합니다: clean = new bool?[rows.Length] |
| 352 | local-declaration | 지역 변수를 선언합니다: var hasAssignedPoint = false; |
| 352 | variable-initializer | 변수의 초기값을 지정합니다: hasAssignedPoint = false |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, rows.Length) |
| 369 | local-declaration | 지역 변수를 선언합니다: var indices = Enumerable.Range(0, rows.Length); |
| 369 | variable-initializer | 변수의 초기값을 지정합니다: indices = Enumerable.Range(0, rows.Length) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indices.Where(IsClean).Take(count).ToArray() |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indices.Where(IsClean).Take(count) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indices.Where(IsClean) |
| 370 | local-declaration | 지역 변수를 선언합니다: var available = indices.Where(IsClean).Take(count).ToArray(); |
| 370 | variable-initializer | 변수의 초기값을 지정합니다: available = indices.Where(IsClean).Take(count).ToArray() |
| 371 | if | 조건에 따라 분기합니다: if (available.Length < count) |
| 373 | continue | 다음 반복으로 진행합니다: continue; |
| 373 | if | 조건에 따라 분기합니다: if (!hasAssignedPoint) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(configuration, []) { ValidationMessage = $"CELL {cellNo:00}: FINE {count}줄 검사에 사용할 수 있는 마스킹 없는 줄이 {available.Length}개뿐입니다." } |
| 374 | return | 호출자에게 값 또는 제어를 반환합니다: return new(configuration, []) { ValidationMessage = $"CELL {cellNo:00}: FINE {count}줄 검사에 사용할 수 있는 마스킹 없는 줄이 {available.Length}개뿐입니다." }; |
| 376 | assignment | 값을 대상에 대입합니다: ValidationMessage = $"CELL {cellNo:00}: FINE {count}줄 검사에 사용할 수 있는 마스킹 없는 줄이 {available.Length}개뿐입니다." |
| 380 | local-declaration | 지역 변수를 선언합니다: var chosen = new int[count]; |
| 380 | variable-initializer | 변수의 초기값을 지정합니다: chosen = new int[count] |
| 403 | if | 조건에 따라 분기합니다: if (count == 1) |
| 404 | assignment | 값을 대상에 대입합니다: chosen[0] = Closest(0, rows.Length - 1, (y[rows[0]] + y[rows[^1]]) / 2) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Closest(0, rows.Length - 1, (y[rows[0]] + y[rows[^1]]) / 2) |
| 405 | else | 앞 조건이 거짓인 경로입니다: else |
| 407 | assignment | 값을 대상에 대입합니다: chosen[0] = available[0] |
| 408 | assignment | 값을 대상에 대입합니다: chosen[^1] = indices.Reverse().First(IsClean) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indices.Reverse().First(IsClean) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indices.Reverse() |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectInterior(0, count - 1) |
| 412 | variable-initializer | 변수의 초기값을 지정합니다: line = 0 |
| 412 | for | 초기화·조건·증감이 있는 반복입니다: for (var line = 0; line < chosen.Length; line++) |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: getRow(rows[chosen[line]]) |
| 413 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in getRow(rows[chosen[line]])) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignX) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignY) |
| 415 | if | 조건에 따라 분기합니다: if (point.HeadNo > 0 && double.IsFinite(point.DesignX) && double.IsFinite(point.DesignY)) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Add(CreateTarget(point, $"CELL {point.CellNo:00} LINE {line + 1}")) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateTarget(point, $"CELL {point.CellNo:00} LINE {line + 1}") |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(configuration, selected) |
| 420 | return | 호출자에게 값 또는 제어를 반환합니다: return new(configuration, selected); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildFine"]
 N0["L346 foreach"]
 M -->|포함| N0
 N1["L371 if"]
 N0 -->|포함| N1
 N2["L373 if"]
 N1 -->|포함| N2
 N3["L403 if"]
 N0 -->|포함| N3
 N4["L405 else"]
 N3 -->|포함| N4
 N5["L412 for"]
 N0 -->|포함| N5
 N6["L413 foreach"]
 N5 -->|포함| N6
 N7["L415 if"]
 N6 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsClean` · L353–367

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:353–367](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L353-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool IsClean(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| index | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 358 | getRow | resolved · 동적 구현 선택 가능 | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Func<int, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Invoke(int) |
| 361 | point.ExclusionReason.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 362 | IsExecutablePoint | resolved | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsExecutablePoint(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:278 |
| 364 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 355 | if | 조건에 따라 분기합니다: if (clean[index] is bool cached) |
| 355 | return | 호출자에게 값 또는 제어를 반환합니다: return cached; |
| 356 | local-declaration | 지역 변수를 선언합니다: var hasMask = false; |
| 356 | variable-initializer | 변수의 초기값을 지정합니다: hasMask = false |
| 357 | local-declaration | 지역 변수를 선언합니다: var hasTarget = false; |
| 357 | variable-initializer | 변수의 초기값을 지정합니다: hasTarget = false |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: getRow(rows[index]) |
| 358 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in getRow(rows[index])) |
| 360 | assignment | 값을 대상에 대입합니다: hasAssignedPoint &#124;= point.HeadNo > 0 |
| 361 | assignment | 값을 대상에 대입합니다: hasMask &#124;= point.ExclusionReason.StartsWith("MASKING", StringComparison.OrdinalIgnoreCase) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.ExclusionReason.StartsWith("MASKING", StringComparison.OrdinalIgnoreCase) |
| 362 | assignment | 값을 대상에 대입합니다: hasTarget &#124;= IsExecutablePoint(point) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsExecutablePoint(point) |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y[rows[index]]) |
| 364 | local-declaration | 지역 변수를 선언합니다: var eligible = !hasMask && hasTarget && double.IsFinite(y[rows[index]]); |
| 364 | variable-initializer | 변수의 초기값을 지정합니다: eligible = !hasMask && hasTarget && double.IsFinite(y[rows[index]]) |
| 365 | assignment | 값을 대상에 대입합니다: clean[index] = eligible |
| 366 | return | 호출자에게 값 또는 제어를 반환합니다: return eligible; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsClean"]
 N0["L355 if"]
 M -->|포함| N0
 N1["L358 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Nearest` · L381–382

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:381–382](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L381-L382)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<int> Nearest(int, int, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<int> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| start | int | None | False /  |
| end | int | None | False /  |
| targetY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L385-L385) | Nearest | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L386-L386) | Nearest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 381 | Enumerable.Range(start, end - start + 1) .OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, double>(System.Func<int, double>) |
| 381 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 382 | CoordinateKey | resolved | double Drilling.Common.Review.CReviewRulePlanBuilder.CoordinateKey(double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:485 |
| 382 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(start, end - start + 1) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(start, end - start + 1) .OrderBy(index => CoordinateKey(Math.Abs(y[rows[index]] - targetY))) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CoordinateKey(Math.Abs(y[rows[index]] - targetY)) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(y[rows[index]] - targetY) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Closest` · L383–387

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:383–387](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L383-L387)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Closest(int, int, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| start | int | None | False /  |
| end | int | None | False /  |
| targetY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:398–398](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L398-L398) | Closest | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:404–404](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L404-L404) | Closest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 385 | Nearest(0, rows.Length - 1, targetY).First | resolved | int System.Collections.Generic.IEnumerable<int>.First<int>() |
| 385 | Nearest | resolved | System.Collections.Generic.IEnumerable<int> Nearest(int, int, double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:381 |
| 386 | Nearest(start, end, original).First | resolved | int System.Collections.Generic.IEnumerable<int>.First<int>(System.Func<int, bool>) |
| 386 | Nearest | resolved | System.Collections.Generic.IEnumerable<int> Nearest(int, int, double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:381 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Nearest(0, rows.Length - 1, targetY).First() |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Nearest(0, rows.Length - 1, targetY) |
| 385 | local-declaration | 지역 변수를 선언합니다: var original = y[rows[Nearest(0, rows.Length - 1, targetY).First()]]; |
| 385 | variable-initializer | 변수의 초기값을 지정합니다: original = y[rows[Nearest(0, rows.Length - 1, targetY).First()]] |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Nearest(start, end, original).First(IsClean) |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Nearest(start, end, original) |
| 386 | return | 호출자에게 값 또는 제어를 반환합니다: return Nearest(start, end, original).First(IsClean); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectInterior` · L388–401

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:388–401](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L388-L401)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void SelectInterior(int, int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| left | int | None | False /  |
| right | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L399-L399) | SelectInterior | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:400–400](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L400-L400) | SelectInterior | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L409-L409) | SelectInterior | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 393 | Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1) .Where(IsClean).Skip(slot - left - 1).First | resolved | int System.Collections.Generic.IEnumerable<int>.First<int>() |
| 393 | Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1) .Where(IsClean).Skip | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Skip<int>(int) |
| 393 | Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 393 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 395 | Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1).Reverse() .Where(IsClean).Skip(right - slot - 1).First | resolved | int System.Collections.Generic.IEnumerable<int>.First<int>() |
| 395 | Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1).Reverse() .Where(IsClean).Skip | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Skip<int>(int) |
| 395 | Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1).Reverse() .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 395 | Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1).Reverse | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Reverse<int>() |
| 395 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 398 | Closest | resolved | int Closest(int, int, double) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:383 |
| 399 | SelectInterior | resolved | void SelectInterior(int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:388 |
| 400 | SelectInterior | resolved | void SelectInterior(int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:388 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 390 | if | 조건에 따라 분기합니다: if (right - left < 2) |
| 390 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 392 | local-declaration | 지역 변수를 선언합니다: var slot = (left + right) / 2; |
| 392 | variable-initializer | 변수의 초기값을 지정합니다: slot = (left + right) / 2 |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1) |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1) .Where(IsClean).Skip(slot - left - 1).First() |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1) .Where(IsClean).Skip(slot - left - 1) |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1) .Where(IsClean) |
| 393 | local-declaration | 지역 변수를 선언합니다: var lower = Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1) .Where(IsClean).Skip(slot - left - 1).First(); |
| 393 | variable-initializer | 변수의 초기값을 지정합니다: lower = Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1) .Where(IsClean).Skip(slot - left - 1).First() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1).Reverse() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1).Reverse() .Where(IsClean).Skip(right - slot - 1).First() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1).Reverse() .Where(IsClean).Skip(right - slot - 1) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1).Reverse() .Where(IsClean) |
| 395 | local-declaration | 지역 변수를 선언합니다: var upper = Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1).Reverse() .Where(IsClean).Skip(right - slot - 1).First(); |
| 395 | variable-initializer | 변수의 초기값을 지정합니다: upper = Enumerable.Range(chosen[left] + 1, chosen[right] - chosen[left] - 1).Reverse() .Where(IsClean).Skip(right - slot - 1).First() |
| 397 | local-declaration | 지역 변수를 선언합니다: var targetY = y[rows[0]] + (y[rows[^1]] - y[rows[0]]) * slot / (count - 1); |
| 397 | variable-initializer | 변수의 초기값을 지정합니다: targetY = y[rows[0]] + (y[rows[^1]] - y[rows[0]]) * slot / (count - 1) |
| 398 | assignment | 값을 대상에 대입합니다: chosen[slot] = Closest(lower, upper, targetY) |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Closest(lower, upper, targetY) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectInterior(left, slot) |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectInterior(slot, right) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectInterior"]
 N0["L390 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnumerateFineCells` · L423–444

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:423–444](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L423-L444)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<(int CellNo, double[] Y, System.Func<int, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> GetRow)> Drilling.Common.Review.CReviewRulePlanBuilder.EnumerateFineCells(Drilling.Common.Review.ST_REVIEW_PLAN) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<(int CellNo, double[] Y, System.Func<int, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> GetRow)> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:346–346](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L346-L346) | EnumerateFineCells | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 427 | EnumerateCells | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice> Drilling.Common.Review.CReviewRulePlanBuilder.EnumerateCells(Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:303 |
| 429 | Enumerable.Range(0, cell.Rows).Select(row => (GetPoint(plan, cell, row, 0).DesignY + GetPoint(plan, cell, row, cell.Columns - 1).DesignY) / 2).ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 429 | Enumerable.Range(0, cell.Rows).Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<int>.Select<int, double>(System.Func<int, double>) |
| 429 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 430 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 430 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 431 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 432 | Enumerable.Range(0, cell.Columns).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) |
| 432 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 432 | GetPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:456 |
| 438 | plan.Points.Where(point => point.CellNo > 0).GroupBy(point => point.CellNo).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.OrderBy<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>) |
| 438 | plan.Points.Where(point => point.CellNo > 0).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GroupBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 438 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 440 | cell.GroupBy(point => (point.ShotNo - 1) / Math.Max(1, point.PixelCountX)) .OrderBy(row => row.Key).Select(row => row.OrderBy(point => point.ShotNo).ToArray()).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[][] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT[]>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT[]>() |
| 440 | cell.GroupBy(point => (point.ShotNo - 1) / Math.Max(1, point.PixelCountX)) .OrderBy(row => row.Key).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT[]> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Select<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_PLAN_POINT[]>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_PLAN_POINT[]>) |
| 440 | cell.GroupBy(point => (point.ShotNo - 1) / Math.Max(1, point.PixelCountX)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.OrderBy<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>) |
| 440 | cell.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GroupBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 440 | Math.Max | resolved | int System.Math.Max(int, int) |
| 441 | row.OrderBy(point => point.ShotNo).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 441 | row.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.OrderBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 442 | rows.Select(row => row.Average(point => point.DesignY)).ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 442 | rows.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT[]>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT[], double>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT[], double>) |
| 442 | row.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Average<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 425 | if | 조건에 따라 분기합니다: if (plan.Points is IReviewCellPointSource) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateCells(plan) |
| 427 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in EnumerateCells(plan)) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, cell.Rows) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, cell.Rows).Select(row => (GetPoint(plan, cell, row, 0).DesignY + GetPoint(plan, cell, row, cell.Columns - 1).DesignY) / 2).ToArray() |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, cell.Rows).Select(row => (GetPoint(plan, cell, row, 0).DesignY + GetPoint(plan, cell, row, cell.Columns - 1).DesignY) / 2) |
| 429 | local-declaration | 지역 변수를 선언합니다: var y = Enumerable.Range(0, cell.Rows).Select(row => (GetPoint(plan, cell, row, 0).DesignY + GetPoint(plan, cell, row, cell.Columns - 1).DesignY) / 2).ToArray(); |
| 429 | variable-initializer | 변수의 초기값을 지정합니다: y = Enumerable.Range(0, cell.Rows).Select(row => (GetPoint(plan, cell, row, 0).DesignY + GetPoint(plan, cell, row, cell.Columns - 1).DesignY) / 2).ToArray() |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, row, 0) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, row, cell.Columns - 1) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, 0, 0) |
| 431 | yield | 열거값/종료를 전달합니다: yield return (GetPoint(plan, cell, 0, 0).CellNo, y, row => Enumerable.Range(0, cell.Columns).Select(column => GetPoint(plan, cell, row, column))); |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, cell.Columns).Select(column => GetPoint(plan, cell, row, column)) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, cell.Columns) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPoint(plan, cell, row, column) |
| 434 | yield | 열거값/종료를 전달합니다: yield break; |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0).GroupBy(point => point.CellNo).OrderBy(cell => cell.Key) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0).GroupBy(point => point.CellNo) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => point.CellNo > 0) |
| 438 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in plan.Points.Where(point => point.CellNo > 0).GroupBy(point => point.CellNo).OrderBy(cell => cell.Key)) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.GroupBy(point => (point.ShotNo - 1) / Math.Max(1, point.PixelCountX)) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, point.PixelCountX) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.GroupBy(point => (point.ShotNo - 1) / Math.Max(1, point.PixelCountX)) .OrderBy(row => row.Key).Select(row => row.OrderBy(point => point.ShotNo).ToArray()).ToArray() |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.GroupBy(point => (point.ShotNo - 1) / Math.Max(1, point.PixelCountX)) .OrderBy(row => row.Key).Select(row => row.OrderBy(point => point.ShotNo).ToArray()) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.GroupBy(point => (point.ShotNo - 1) / Math.Max(1, point.PixelCountX)) .OrderBy(row => row.Key) |
| 440 | local-declaration | 지역 변수를 선언합니다: var rows = cell.GroupBy(point => (point.ShotNo - 1) / Math.Max(1, point.PixelCountX)) .OrderBy(row => row.Key).Select(row => row.OrderBy(point => point.ShotNo).ToArray()).ToArray(); |
| 440 | variable-initializer | 변수의 초기값을 지정합니다: rows = cell.GroupBy(point => (point.ShotNo - 1) / Math.Max(1, point.PixelCountX)) .OrderBy(row => row.Key).Select(row => row.OrderBy(point => point.ShotNo).ToArray()).ToArray() |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.OrderBy(point => point.ShotNo).ToArray() |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.OrderBy(point => point.ShotNo) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select(row => row.Average(point => point.DesignY)).ToArray() |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select(row => row.Average(point => point.DesignY)) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Average(point => point.DesignY) |
| 442 | yield | 열거값/종료를 전달합니다: yield return (cell.Key, rows.Select(row => row.Average(point => point.DesignY)).ToArray(), row => rows[row]); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnumerateFineCells"]
 N0["L425 if"]
 M -->|포함| N0
 N1["L427 foreach"]
 N0 -->|포함| N1
 N2["L438 foreach"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DistanceToRange` · L446–454

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:446–454](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L446-L454)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Review.CReviewRulePlanBuilder.DistanceToRange(double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |
| minimum | double | None | False /  |
| maximum | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L153-L153) | DistanceToRange | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 448 | if | 조건에 따라 분기합니다: if (value < minimum) |
| 450 | return | 호출자에게 값 또는 제어를 반환합니다: return minimum - value; |
| 453 | conditional-expression | 조건에 따라 결과식을 선택합니다: value > maximum ? value - maximum : 0.0 |
| 453 | return | 호출자에게 값 또는 제어를 반환합니다: return value > maximum ? value - maximum : 0.0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DistanceToRange"]
 N0["L448 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPoint` · L456–456

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:456–456](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L456-L456)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Drilling.Common.Review.CReviewRulePlanBuilder.GetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice, int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| cell | Drilling.Common.Review.CReviewRulePlanBuilder.CellSlice | None | False /  |
| row | int | None | False /  |
| column | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L41-L41) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L44-L44) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L56-L56) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L88-L88) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L91-L91) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L120-L120) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L175-L175) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L175-L175) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L195-L195) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L204-L204) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:292–292](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L292-L292) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:430–430](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L430-L430) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:430–430](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L430-L430) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:431–431](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L431-L431) | GetPoint | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:432–432](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L432-L432) | GetPoint | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 456 | conditional-expression | 조건에 따라 결과식을 선택합니다: cell.Points is null ? plan.Points[cell.Start + (row * cell.Columns) + column] : cell.Points[(row * cell.Columns) + column] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FineCellRows` · L457–468

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:457–468](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L457-L468)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> Drilling.Common.Review.CReviewRulePlanBuilder.FineCellRows(System.Collections.Generic.IReadOnlyList<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>, int, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rows | System.Collections.Generic.IReadOnlyList<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> | None | False /  |
| requestedCount | int | None | False /  |
| minimumY | double | None | False /  |
| maximumY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L274-L274) | FineCellRows | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 459 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 459 | Math.Min | resolved | int System.Math.Min(int, int) |
| 461 | Enumerable.Range(0, count).Select(index => minimumY + ((maximumY - minimumY) * index / (count - 1.0))).ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 461 | Enumerable.Range(0, count).Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<int>.Select<int, double>(System.Func<int, double>) |
| 461 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 467 | targets.Select(target => rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key).First()).DistinctBy(row => row.Key).OrderBy(row => row.Key).ToArray | resolved | System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.ToArray<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>() |
| 467 | targets.Select(target => rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key).First()).DistinctBy(row => row.Key).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.OrderBy<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double>(System.Func<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double>) |
| 467 | targets.Select(target => rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key).First()).DistinctBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.DistinctBy<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double>(System.Func<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double>) |
| 467 | targets.Select | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<double>.Select<double, System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>(System.Func<double, System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>) |
| 467 | rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key).First | resolved | System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.First<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>() |
| 467 | rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.ThenBy<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double>(System.Func<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double>) |
| 467 | rows.OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.OrderBy<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double>(System.Func<System.Linq.IGrouping<double, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double>) |
| 467 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(requestedCount, 1, Math.Min(7, rows.Count)) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(7, rows.Count) |
| 459 | local-declaration | 지역 변수를 선언합니다: var count = Math.Clamp(requestedCount, 1, Math.Min(7, rows.Count)); |
| 459 | variable-initializer | 변수의 초기값을 지정합니다: count = Math.Clamp(requestedCount, 1, Math.Min(7, rows.Count)) |
| 460 | local-declaration | 지역 변수를 선언합니다: var centerY = minimumY + ((maximumY - minimumY) / 2.0); |
| 460 | variable-initializer | 변수의 초기값을 지정합니다: centerY = minimumY + ((maximumY - minimumY) / 2.0) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, count).Select(index => minimumY + ((maximumY - minimumY) * index / (count - 1.0))).ToArray() |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, count).Select(index => minimumY + ((maximumY - minimumY) * index / (count - 1.0))) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, count) |
| 461 | conditional-expression | 조건에 따라 결과식을 선택합니다: count == 1 ? [centerY] : Enumerable.Range(0, count).Select(index => minimumY + ((maximumY - minimumY) * index / (count - 1.0))).ToArray() |
| 461 | local-declaration | 지역 변수를 선언합니다: var targets = count == 1 ? [centerY] : Enumerable.Range(0, count).Select(index => minimumY + ((maximumY - minimumY) * index / (count - 1.0))).ToArray(); |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: targets = count == 1 ? [centerY] : Enumerable.Range(0, count).Select(index => minimumY + ((maximumY - minimumY) * index / (count - 1.0))).ToArray() |
| 462 | if | 조건에 따라 분기합니다: if ((count & 1) == 1) |
| 464 | assignment | 값을 대상에 대입합니다: targets[count / 2] = centerY |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(target => rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key).First()).DistinctBy(row => row.Key).OrderBy(row => row.Key).ToArray() |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(target => rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key).First()).DistinctBy(row => row.Key).OrderBy(row => row.Key) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(target => rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key).First()).DistinctBy(row => row.Key) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(target => rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key).First()) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key).First() |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.OrderBy(row => Math.Abs(row.Key - target)) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(row.Key - target) |
| 467 | return | 호출자에게 값 또는 제어를 반환합니다: return targets.Select(target => rows.OrderBy(row => Math.Abs(row.Key - target)).ThenBy(row => row.Key).First()).DistinctBy(row => row.Key).OrderBy(row => row.Key).ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FineCellRows"]
 N0["L462 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateTarget` · L470–475

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:470–475](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L470-L475)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_RULE_TARGET Drilling.Common.Review.CReviewRulePlanBuilder.CreateTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_RULE_TARGET |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |
| role | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L25-L25) | CreateTarget | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L69-L69) | CreateTarget | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L135-L135) | CreateTarget | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L274-L274) | CreateTarget | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L295-L295) | CreateTarget | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:416–416](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L416-L416) | CreateTarget | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 472 | Math.Max | resolved | int System.Math.Max(int, int) |
| 473 | Math.Max | resolved | int System.Math.Max(int, int) |
| 474 | new | resolved | Drilling.Common.Review.ST_REVIEW_RULE_TARGET.ST_REVIEW_RULE_TARGET(string, int, int, int, int, string) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:557 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, point.PixelCountX) |
| 472 | local-declaration | 지역 변수를 선언합니다: var columns = Math.Max(1, point.PixelCountX); |
| 472 | variable-initializer | 변수의 초기값을 지정합니다: columns = Math.Max(1, point.PixelCountX) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.ShotNo - 1) |
| 473 | local-declaration | 지역 변수를 선언합니다: var index = Math.Max(0, point.ShotNo - 1); |
| 473 | variable-initializer | 변수의 초기값을 지정합니다: index = Math.Max(0, point.ShotNo - 1) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.ShotKey, point.HeadNo, point.CellNo, (index / columns) + 1, (index % columns) + 1, role) |
| 474 | return | 호출자에게 값 또는 제어를 반환합니다: return new(point.ShotKey, point.HeadNo, point.CellNo, (index / columns) + 1, (index % columns) + 1, role); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetPoint` · L477–483

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:477–483](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L477-L483)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.Common.Review.CReviewRulePlanBuilder.TryGetPoint(Drilling.Common.Review.ST_REVIEW_PLAN, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L24-L24) | TryGetPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 479 | key.IndexOf | resolved | int string.IndexOf(string, System.StringComparison) |
| 480 | int.TryParse | resolved | bool int.TryParse(System.ReadOnlySpan<char>, out int) |
| 480 | key.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int, int) |
| 480 | int.TryParse | resolved | bool int.TryParse(System.ReadOnlySpan<char>, out int) |
| 480 | key.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int) |
| 482 | plan.FindPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.Common.Review.ST_REVIEW_PLAN.FindPoint(int, int) · Drilling.Common/Review/CReviewManager.cs:4177 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.IndexOf("_SHOT", StringComparison.Ordinal) |
| 479 | local-declaration | 지역 변수를 선언합니다: var separator = key.IndexOf("_SHOT", StringComparison.Ordinal); |
| 479 | variable-initializer | 변수의 초기값을 지정합니다: separator = key.IndexOf("_SHOT", StringComparison.Ordinal) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(key.AsSpan(4, separator - 4), out var cell) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.AsSpan(4, separator - 4) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(key.AsSpan(separator + 5), out var shot) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.AsSpan(separator + 5) |
| 480 | if | 조건에 따라 분기합니다: if (separator <= 4 &#124;&#124; plan.CellCount <= 0 &#124;&#124; !int.TryParse(key.AsSpan(4, separator - 4), out var cell) &#124;&#124; !int.TryParse(key.AsSpan(separator + 5), out var shot)) |
| 481 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.FindPoint(cell, shot) |
| 482 | conditional-expression | 조건에 따라 결과식을 선택합니다: cell >= 1 && cell <= plan.CellCount && shot >= 1 ? plan.FindPoint(cell, shot) : null |
| 482 | return | 호출자에게 값 또는 제어를 반환합니다: return cell >= 1 && cell <= plan.CellCount && shot >= 1 ? plan.FindPoint(cell, shot) : null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetPoint"]
 N0["L480 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CoordinateKey` · L485–485

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:485–485](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L485-L485)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Review.CReviewRulePlanBuilder.CoordinateKey(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:273–273](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L273-L273) | CoordinateKey | False |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L382-L382) | CoordinateKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 485 | Math.Round | resolved | double System.Math.Round(double, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(value, 6) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectEdgeShotKeys` · L488–496

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:488–496](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L488-L496)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.Common.Review.CReviewRulePlanBuilder.SelectEdgeShotKeys(Drilling.Common.Review.ST_REVIEW_PLAN) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyCollection<string> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.cs:2296–2296](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.cs#L2296-L2296) | CReviewRulePlanBuilder.SelectEdgeShotKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 495 | plan.Points.Where(IsCellEdgeShot).Select(SelectShotKey).Distinct(StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 495 | plan.Points.Where(IsCellEdgeShot).Select(SelectShotKey).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 495 | plan.Points.Where(IsCellEdgeShot).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>) |
| 495 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsCellEdgeShot).Select(SelectShotKey).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsCellEdgeShot).Select(SelectShotKey).Distinct(StringComparer.OrdinalIgnoreCase) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsCellEdgeShot).Select(SelectShotKey) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsCellEdgeShot) |
| 495 | return | 호출자에게 값 또는 제어를 반환합니다: return plan.Points.Where(IsCellEdgeShot).Select(SelectShotKey).Distinct(StringComparer.OrdinalIgnoreCase).ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectShotKey` · L490–493

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:490–493](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L490-L493)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectShotKey(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 492 | return | 호출자에게 값 또는 제어를 반환합니다: return point.ShotKey; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectCenterShotKeys` · L498–506

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:498–506](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L498-L506)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.Common.Review.CReviewRulePlanBuilder.SelectCenterShotKeys(Drilling.Common.Review.ST_REVIEW_PLAN) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyCollection<string> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.cs:2302–2302](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.cs#L2302-L2302) | CReviewRulePlanBuilder.SelectCenterShotKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 505 | plan.Points.Where(IsCellCenterShot).Select(SelectShotKey).Distinct(StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 505 | plan.Points.Where(IsCellCenterShot).Select(SelectShotKey).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 505 | plan.Points.Where(IsCellCenterShot).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>) |
| 505 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsCellCenterShot).Select(SelectShotKey).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsCellCenterShot).Select(SelectShotKey).Distinct(StringComparer.OrdinalIgnoreCase) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsCellCenterShot).Select(SelectShotKey) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsCellCenterShot) |
| 505 | return | 호출자에게 값 또는 제어를 반환합니다: return plan.Points.Where(IsCellCenterShot).Select(SelectShotKey).Distinct(StringComparer.OrdinalIgnoreCase).ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectShotKey` · L500–503

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:500–503](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L500-L503)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectShotKey(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 502 | return | 호출자에게 값 또는 제어를 반환합니다: return point.ShotKey; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsCellEdgeShot` · L508–516

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:508–516](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L508-L516)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsCellEdgeShot(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewRulePlanBuilder.cs:520–520](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L520-L520) | IsCellEdgeShot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 510 | Math.Max | resolved | int System.Math.Max(int, int) |
| 511 | Math.Max | resolved | int System.Math.Max(int, int) |
| 512 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, point.PixelCountX) |
| 510 | local-declaration | 지역 변수를 선언합니다: var columnCount = Math.Max(1, point.PixelCountX); |
| 510 | variable-initializer | 변수의 초기값을 지정합니다: columnCount = Math.Max(1, point.PixelCountX) |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, point.PixelCountY) |
| 511 | local-declaration | 지역 변수를 선언합니다: var rowCount = Math.Max(1, point.PixelCountY); |
| 511 | variable-initializer | 변수의 초기값을 지정합니다: rowCount = Math.Max(1, point.PixelCountY) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, point.ShotNo - 1) |
| 512 | local-declaration | 지역 변수를 선언합니다: var zeroBasedShotNo = Math.Max(0, point.ShotNo - 1); |
| 512 | variable-initializer | 변수의 초기값을 지정합니다: zeroBasedShotNo = Math.Max(0, point.ShotNo - 1) |
| 513 | local-declaration | 지역 변수를 선언합니다: var column = zeroBasedShotNo % columnCount; |
| 513 | variable-initializer | 변수의 초기값을 지정합니다: column = zeroBasedShotNo % columnCount |
| 514 | local-declaration | 지역 변수를 선언합니다: var row = zeroBasedShotNo / columnCount; |
| 514 | variable-initializer | 변수의 초기값을 지정합니다: row = zeroBasedShotNo / columnCount |
| 515 | return | 호출자에게 값 또는 제어를 반환합니다: return column == 0 &#124;&#124; column == columnCount - 1 &#124;&#124; row == 0 &#124;&#124; row == rowCount - 1; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsCellCenterShot` · L518–521

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:518–521](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L518-L521)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsCellCenterShot(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:41:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 520 | IsCellEdgeShot | resolved | bool Drilling.Common.Review.CReviewRulePlanBuilder.IsCellEdgeShot(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:508 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsCellEdgeShot(point) |
| 520 | return | 호출자에게 값 또는 제어를 반환합니다: return !IsCellEdgeShot(point); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Simple` · L527–527

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L527-L527)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE.Simple |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25053:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Rough` · L528–528

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:528–528](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L528-L528)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE.Rough |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25053:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Fine` · L529–529

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:529–529](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L529-L529)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE.Fine |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25053:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Edge` · L530–530

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:530–530](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L530-L530)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE.Edge |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25053:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Head` · L535–535

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:535–535](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L535-L535)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE.Head |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25174:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `HeadCell` · L536–536

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:536–536](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L536-L536)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE.HeadCell |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25174:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `First` · L541–541

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:541–541](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L541-L541)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE.First |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25267:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Center` · L542–542

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:542–542](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L542-L542)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE.Center |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25267:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Last` · L543–543

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:543–543](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L543-L543)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE.Last |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25267:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsZeroLineFollowUp` · L555–555

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:555–555](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L555-L555)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION.IsZeroLineFollowUp |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25372:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsZeroLineFollowUp` · L555–555

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:555–555](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L555-L555)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION.IsZeroLineFollowUp.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25372:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsZeroLineFollowUp` · L555–555

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:555–555](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L555-L555)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION.IsZeroLineFollowUp.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25372:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShotKeys` · L560–560

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:560–560](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L560-L560)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ShotKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyCollection<string> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25852:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 560 | Targets.Select(target => target.ShotKey).Distinct(StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 560 | Targets.Select(target => target.ShotKey).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 560 | Targets.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RULE_TARGET>.Select<Drilling.Common.Review.ST_REVIEW_RULE_TARGET, string>(System.Func<Drilling.Common.Review.ST_REVIEW_RULE_TARGET, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Targets.Select(target => target.ShotKey).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Targets.Select(target => target.ShotKey).Distinct(StringComparer.OrdinalIgnoreCase) |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Targets.Select(target => target.ShotKey) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShotKeys` · L560–560

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:560–560](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L560-L560)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyCollection<string> Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ShotKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyCollection<string> |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25852:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ValidationMessage` · L561–561

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:561–561](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L561-L561)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ValidationMessage |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25852:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ValidationMessage` · L561–561

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:561–561](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L561-L561)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ValidationMessage.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25852:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ValidationMessage` · L561–561

[Drilling.Common/Review/CReviewRulePlanBuilder.cs:561–561](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs#L561-L561)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ST_REVIEW_RULE_PLAN.ValidationMessage.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/CReviewRulePlanBuilder.cs:25852:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Review/CReviewRulePlanBuilder.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
