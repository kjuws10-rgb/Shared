# Drilling.Common/Review/CManualInspectionCoordinateBridge.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 4d1753b71ff3fb62b022b362e94f95c9832452841d3c81f21b38ee3b1c21640c |
| 파일 분류 | code |
| 원본 크기/행 | 5,792 bytes / 93 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs) |

## 파일의 역할과 읽는 순서

리뷰 계획·측정·결과 해석 계층입니다. 물리 이동 좌표와 Vision 식별 패킷, 측정 저장의 역할을 별도로 확인합니다.

![파일 관계도](../../../diagrams/files/42351fc177ee4cd27b1a.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionCoordinateBridge | ClassDeclaration | 13–93 | CManualInspectionCoordinateBridge |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| FromVision | MethodDeclaration | L15–20 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| FromStage | MethodDeclaration | L27–35 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromStage(double, double, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| FromFile | MethodDeclaration | L37–43 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| ToFile | MethodDeclaration | L45–50 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Review.CManualInspectionCoordinateBridge.ToFile(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| EvaluateField | MethodDeclaration | L58–84 | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) |
| Number | MethodDeclaration | L86–92 | double Drilling.Common.Review.CManualInspectionCoordinateBridge.Number(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `FromVision` · L15–20

[Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L15-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:454:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rawXmm | double | None | False /  |
| rawYmm | double | None | False /  |
| visionFlip | Drilling.Common.Review.EN_VISION_FLIP_TYPE | None | False /  |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:892–893](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L892-L893) | CManualInspectionCoordinateBridge.FromVision | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:942–942](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L942-L942) | CManualInspectionCoordinateBridge.FromVision | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:185–186](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L185-L186) | CManualInspectionCoordinateBridge.FromVision | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L29-L29) | CManualInspectionCoordinateBridge.FromVision | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L78-L78) | CManualInspectionCoordinateBridge.FromVision | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L31-L31) | CManualInspectionCoordinateBridge.FromVision | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L39-L39) | CManualInspectionCoordinateBridge.FromVision | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L42-L42) | CManualInspectionCoordinateBridge.FromVision | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | CReviewManager.VisionErrorToStageOffset | candidate | OverloadResolutionFailure |
| 19 | FromStage | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromStage(double, double, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:27 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.VisionErrorToStageOffset(rawXmm, rawYmm, visionFlip) |
| 18 | local-declaration | 지역 변수를 선언합니다: var stage = CReviewManager.VisionErrorToStageOffset(rawXmm, rawYmm, visionFlip); |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: stage = CReviewManager.VisionErrorToStageOffset(rawXmm, rawYmm, visionFlip) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FromStage(stage.X, stage.Y, parameters, headNo) |
| 19 | return | 호출자에게 값 또는 제어를 반환합니다: return FromStage(stage.X, stage.Y, parameters, headNo); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FromStage` · L27–35

[Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:27–35](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L27-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromStage(double, double, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:454:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// Existing Result CSV's VISION_FLIP_CONVERT fields have already passed Vision Flip.
    /// Applying Vision Flip a second time would reverse some heads. Resolve the Scanner/Design
    /// direction through the same production converters used when machining consumes its offsets.
    /// </summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| xMm | double | None | False /  |
| yMm | double | None | False /  |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L19-L19) | FromStage | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L369-L369) | CManualInspectionCoordinateBridge.FromStage | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:302–303](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L302-L303) | CManualInspectionCoordinateBridge.FromStage | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L406-L406) | CManualInspectionCoordinateBridge.FromStage | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L40-L40) | CManualInspectionCoordinateBridge.FromStage | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L67-L67) | CManualInspectionCoordinateBridge.FromStage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 30 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 31 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 32 | CScannerAxisTransform.Read(parameters, headNo).Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1256 |
| 32 | CScannerAxisTransform.Read | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1285 |
| 33 | CScannerAxisTransform.ScannerOffsetToDesign | resolved | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.ScannerOffsetToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1318 |
| 34 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(xMm) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(yMm) |
| 30 | if | 조건에 따라 분기합니다: if (!double.IsFinite(xMm) &#124;&#124; !double.IsFinite(yMm)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("측정 편차가 유효한 숫자가 아닙니다.") |
| 31 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("측정 편차가 유효한 숫자가 아닙니다."); |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(parameters, headNo).Apply(xMm, yMm) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(parameters, headNo) |
| 32 | local-declaration | 지역 변수를 선언합니다: var scanner = CScannerAxisTransform.Read(parameters, headNo).Apply(xMm, yMm); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: scanner = CScannerAxisTransform.Read(parameters, headNo).Apply(xMm, yMm) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.ScannerOffsetToDesign(parameters, headNo, scanner.X, scanner.Y) |
| 33 | local-declaration | 지역 변수를 선언합니다: var design = CScannerAxisTransform.ScannerOffsetToDesign(parameters, headNo, scanner.X, scanner.Y); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: design = CScannerAxisTransform.ScannerOffsetToDesign(parameters, headNo, scanner.X, scanner.Y) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(design.X * 1000.0, design.Y * 1000.0) |
| 34 | return | 호출자에게 값 또는 제어를 반환합니다: return new(design.X * 1000.0, design.Y * 1000.0); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FromStage"]
 N0["L30 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FromFile` · L37–43

[Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L37-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:454:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW | None | False /  |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:360–360](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L360-L360) | CManualInspectionCoordinateBridge.FromFile | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:809–809](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L809-L809) | CManualInspectionCoordinateBridge.FromFile | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1039–1039](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1039-L1039) | CManualInspectionCoordinateBridge.FromFile | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1325–1325](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1325-L1325) | CManualInspectionCoordinateBridge.FromFile | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L52-L52) | CManualInspectionCoordinateBridge.FromFile | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L57-L57) | CManualInspectionCoordinateBridge.FromFile | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 40 | CReviewOffsetData.ToDesign | candidate | OverloadResolutionFailure |
| 42 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ToDesign(parameters, headNo, row.ReviewOffsetX, row.ReviewOffsetY, row.IsDesignCoordinate) |
| 40 | local-declaration | 지역 변수를 선언합니다: var design = CReviewOffsetData.ToDesign(parameters, headNo, row.ReviewOffsetX, row.ReviewOffsetY, row.IsDesignCoordinate); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: design = CReviewOffsetData.ToDesign(parameters, headNo, row.ReviewOffsetX, row.ReviewOffsetY, row.IsDesignCoordinate) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(design.X * 1000.0, design.Y * 1000.0) |
| 42 | return | 호출자에게 값 또는 제어를 반환합니다: return new(design.X * 1000.0, design.Y * 1000.0); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToFile` · L45–50

[Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:45–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L45-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Review.CManualInspectionCoordinateBridge.ToFile(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:454:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |
| columns | int | None | False /  |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1107–1107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1107-L1107) | CManualInspectionCoordinateBridge.ToFile | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1188–1188](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1188-L1188) | CManualInspectionCoordinateBridge.ToFile | False |
| [tests/ManualInspection/BackendReadHarness/Program.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L211-L211) | CManualInspectionCoordinateBridge.ToFile | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L62-L62) | CManualInspectionCoordinateBridge.ToFile | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L69-L69) | CManualInspectionCoordinateBridge.ToFile | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 47 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 48 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("저장할 보정값이 유효하지 않습니다.") |
| 47 | if | 조건에 따라 분기합니다: if (!value.IsFinite) |
| 47 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("저장할 보정값이 유효하지 않습니다."); |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo, columns) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, CReviewShotNameFormatter.ToMatrixName(point.ShotNo, columns), value.XUm / 1000.0, value.YUm / 1000.0) { IsDesignCoordinate = true } |
| 48 | return | 호출자에게 값 또는 제어를 반환합니다: return new(point.CellNo, CReviewShotNameFormatter.ToMatrixName(point.ShotNo, columns), value.XUm / 1000.0, value.YUm / 1000.0) { IsDesignCoordinate = true }; |
| 49 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ToFile"]
 N0["L47 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EvaluateField` · L58–84

[Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:58–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L58-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:454:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// ScannerGy in a MOF plan contains the stage-following trajectory, not a stationary field error.
    /// Remove that ideal moving-stage component before testing the stationary command contribution.
    /// Keep Recipe/Default/First/Align/Shift and apply only (F-B)*REVIEW_OFFSET_SCALE once.
    /// This is a point/recipe-field check; the controller's physical software limits remain authoritative.
    /// </summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |
| baseValue | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |
| finalValue | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| limits | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1371–1371](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1371-L1371) | CManualInspectionCoordinateBridge.EvaluateField | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L80-L80) | CManualInspectionCoordinateBridge.EvaluateField | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L89-L89) | CManualInspectionCoordinateBridge.EvaluateField | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L94-L94) | CManualInspectionCoordinateBridge.EvaluateField | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L98-L98) | CManualInspectionCoordinateBridge.EvaluateField | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L99-L99) | CManualInspectionCoordinateBridge.EvaluateField | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L103-L103) | CManualInspectionCoordinateBridge.EvaluateField | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BridgeWriterHarness/Program.cs#L119-L119) | CManualInspectionCoordinateBridge.EvaluateField | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 61 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 62 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 65 | Number | resolved | double Drilling.Common.Review.CManualInspectionCoordinateBridge.Number(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:86 |
| 66 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 67 | CScannerAxisTransform.ScannerOffsetToDesign | resolved | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.ScannerOffsetToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1318 |
| 69 | CScannerAxisTransform.DesignOffsetToScanner | resolved | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.DesignOffsetToScanner(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1306 |
| 70 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 71 | double.Parse | resolved | double double.Parse(string, System.Globalization.NumberStyles, System.IFormatProvider?) |
| 72 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 72 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 75 | CScannerAxisTransform.DesignOffsetToScanner | resolved | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.DesignOffsetToScanner(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1306 |
| 76 | CAlignShotOffsetData.RoundValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:663 |
| 77 | CAlignShotOffsetData.RoundValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:663 |
| 80 | Math.Min | resolved | double System.Math.Min(double, double) |
| 81 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 81 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 81 | Math.Abs | resolved | double System.Math.Abs(double) |
| 81 | Math.Abs | resolved | double System.Math.Abs(double) |
| 82 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(limits.FieldWidthMm) |
| 61 | if | 조건에 따라 분기합니다: if (!baseValue.IsFinite &#124;&#124; !finalValue.IsFinite &#124;&#124; !double.IsFinite(limits.FieldWidthMm) &#124;&#124; limits.FieldWidthMm <= 0) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false, "Field 검사 입력이 유효하지 않습니다.") |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return new(false, "Field 검사 입력이 유효하지 않습니다."); |
| 63 | local-declaration | 지역 변수를 선언합니다: var xKey = $"H{shot.HeadNo:00}_SCAN_FIELD_WIDTH_X"; |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: xKey = $"H{shot.HeadNo:00}_SCAN_FIELD_WIDTH_X" |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(parameters, xKey, $"H{shot.HeadNo:00}_HEAD_FIELD_WIDTH_X") |
| 65 | local-declaration | 지역 변수를 선언합니다: var actualWidth = Number(parameters, xKey, $"H{shot.HeadNo:00}_HEAD_FIELD_WIDTH_X"); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: actualWidth = Number(parameters, xKey, $"H{shot.HeadNo:00}_HEAD_FIELD_WIDTH_X") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false, $"Head {shot.HeadNo}의 Scan Field X 설정을 확인해 주세요.") |
| 66 | if | 조건에 따라 분기합니다: if (!(actualWidth > 0)) |
| 66 | return | 호출자에게 값 또는 제어를 반환합니다: return new(false, $"Head {shot.HeadNo}의 Scan Field X 설정을 확인해 주세요."); |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.ScannerOffsetToDesign(parameters, shot.HeadNo, shot.ScannerGx - shot.FinalScannerOffsetX, shot.ScannerGy - shot.FinalScannerOffsetY) |
| 67 | local-declaration | 지역 변수를 선언합니다: var basis = CScannerAxisTransform.ScannerOffsetToDesign(parameters, shot.HeadNo, shot.ScannerGx - shot.FinalScannerOffsetX, shot.ScannerGy - shot.FinalScannerOffsetY); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: basis = CScannerAxisTransform.ScannerOffsetToDesign(parameters, shot.HeadNo, shot.ScannerGx - shot.FinalScannerOffsetX, shot.ScannerGy - shot.FinalScannerOffsetY) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.DesignOffsetToScanner(parameters, shot.HeadNo, basis.X, 0) |
| 69 | local-declaration | 지역 변수를 선언합니다: var stationary = CScannerAxisTransform.DesignOffsetToScanner(parameters, shot.HeadNo, basis.X, 0); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: stationary = CScannerAxisTransform.DesignOffsetToScanner(parameters, shot.HeadNo, basis.X, 0) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue("REVIEW_OFFSET_SCALE", out var text) |
| 70 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameters.TryGetValue("REVIEW_OFFSET_SCALE", out var text) ? double.Parse(text, NumberStyles.Float, CultureInfo.InvariantCulture) / 100.0 : 1.0 |
| 70 | local-declaration | 지역 변수를 선언합니다: var scale = parameters.TryGetValue("REVIEW_OFFSET_SCALE", out var text) ? double.Parse(text, NumberStyles.Float, CultureInfo.InvariantCulture) / 100.0 : 1.0; |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: scale = parameters.TryGetValue("REVIEW_OFFSET_SCALE", out var text) ? double.Parse(text, NumberStyles.Float, CultureInfo.InvariantCulture) / 100.0 : 1.0 |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(text, NumberStyles.Float, CultureInfo.InvariantCulture) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(scale) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false, "REVIEW_OFFSET_SCALE이 유효하지 않습니다.") |
| 72 | if | 조건에 따라 분기합니다: if (!double.IsFinite(scale) &#124;&#124; scale < 0) |
| 72 | return | 호출자에게 값 또는 제어를 반환합니다: return new(false, "REVIEW_OFFSET_SCALE이 유효하지 않습니다."); |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.DesignOffsetToScanner(parameters, shot.HeadNo, CAlignShotOffsetData.RoundValue(finalValue.XUm / 1000.0), CAlignShotOffsetData.RoundValue(finalValue.YUm / 1000.0)) |
| 75 | local-declaration | 지역 변수를 선언합니다: var next = CScannerAxisTransform.DesignOffsetToScanner(parameters, shot.HeadNo, CAlignShotOffsetData.RoundValue(finalValue.XUm / 1000.0), CAlignShotOffsetData.RoundValue(finalValue.YUm / 1000.0)); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: next = CScannerAxisTransform.DesignOffsetToScanner(parameters, shot.HeadNo, CAlignShotOffsetData.RoundValue(finalValue.XUm / 1000.0), CAlignShotOffsetData.RoundValue(finalValue.YUm / 1000.0)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.RoundValue(finalValue.XUm / 1000.0) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.RoundValue(finalValue.YUm / 1000.0) |
| 78 | local-declaration | 지역 변수를 선언합니다: var gx = stationary.X + shot.FinalScannerOffsetX - shot.ReviewOffsetX + next.X * scale; |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: gx = stationary.X + shot.FinalScannerOffsetX - shot.ReviewOffsetX + next.X * scale |
| 79 | local-declaration | 지역 변수를 선언합니다: var gy = stationary.Y + shot.FinalScannerOffsetY - shot.ReviewOffsetY + next.Y * scale; |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: gy = stationary.Y + shot.FinalScannerOffsetY - shot.ReviewOffsetY + next.Y * scale |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(actualWidth, limits.FieldWidthMm) |
| 80 | local-declaration | 지역 변수를 선언합니다: var half = Math.Min(actualWidth, limits.FieldWidthMm) / 2.0; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: half = Math.Min(actualWidth, limits.FieldWidthMm) / 2.0 |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(gx) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(gy) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(gx) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(gy) |
| 81 | local-declaration | 지역 변수를 선언합니다: var ok = double.IsFinite(gx) && double.IsFinite(gy) && Math.Abs(gx) <= half && Math.Abs(gy) <= half; |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: ok = double.IsFinite(gx) && double.IsFinite(gy) && Math.Abs(gx) <= half && Math.Abs(gy) <= half |
| 82 | conditional-expression | 조건에 따라 결과식을 선택합니다: ok ? "" : $"H{shot.HeadNo:00} Scanner {gx:0.######}/{gy:0.######} mm, 검증 범위 ±{half:0.###} mm" |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ok, ok ? "" : $"H{shot.HeadNo:00} Scanner {gx:0.######}/{gy:0.######} mm, 검증 범위 ±{half:0.###} mm") { ScannerXMm = gx, ScannerYMm = gy } |
| 82 | return | 호출자에게 값 또는 제어를 반환합니다: return new(ok, ok ? "" : $"H{shot.HeadNo:00} Scanner {gx:0.######}/{gy:0.######} mm, 검증 범위 ±{half:0.###} mm") { ScannerXMm = gx, ScannerYMm = gy }; |
| 83 | assignment | 값을 대상에 대입합니다: ScannerXMm = gx |
| 83 | assignment | 값을 대상에 대입합니다: ScannerYMm = gy |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EvaluateField"]
 N0["L61 if"]
 M -->|포함| N0
 N1["L66 if"]
 M -->|포함| N1
 N2["L72 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Number` · L86–92

[Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:86–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L86-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Review.CManualInspectionCoordinateBridge.Number(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:454:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L65-L65) | Number | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | values.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 89 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 90 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.TryGetValue(key, out var text) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 89 | if | 조건에 따라 분기합니다: if (values.TryGetValue(key, out var text) && double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) && double.IsFinite(value)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 90 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |
| 91 | return | 호출자에게 값 또는 제어를 반환합니다: return double.NaN; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Number"]
 N0["L88 foreach"]
 M -->|포함| N0
 N1["L89 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
