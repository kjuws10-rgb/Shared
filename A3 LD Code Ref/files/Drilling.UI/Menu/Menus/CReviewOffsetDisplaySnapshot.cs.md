# Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 1d8ced3c2e95f9c2a4b62af000199ea5ea6a90bba2aa642145f604c81f9c114c |
| 파일 분류 | code |
| 원본 크기/행 | 2,549 bytes / 55 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/b734341e8b2600f5bda7.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CReviewOffsetDisplaySnapshot | ClassDeclaration | 14–55 | CReviewOffsetDisplaySnapshot |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _file | FieldDeclaration | L16–16 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot._file |
| .ctor | ConstructorDeclaration | L17–22 | Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.CReviewOffsetDisplaySnapshot(string, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| RecipeId | PropertyDeclaration | L23–23 | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.RecipeId |
| get_RecipeId | GetAccessorDeclaration | L23–23 | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.RecipeId.get |
| RevisionIdentity | PropertyDeclaration | L24–24 | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.RevisionIdentity |
| get_RevisionIdentity | GetAccessorDeclaration | L24–24 | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.RevisionIdentity.get |
| GetRevisionIdentity | MethodDeclaration | L26–36 | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.GetRevisionIdentity(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| Create | MethodDeclaration | L38–43 | Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.Create(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| ApplyForDisplay | MethodDeclaration | L45–46 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.ApplyForDisplay(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ApplyToCopy | MethodDeclaration | L48–54 | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.ApplyToCopy(System.Collections.Generic.IReadOnlyDictionary<string, string>) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_file` · L16–16

[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot._file |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:432:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L17–22

[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:17–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L17-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.CReviewOffsetDisplaySnapshot(string, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:432:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| revision | string | None | False /  |
| file | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L42-L42) | new | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | assignment | 값을 대상에 대입합니다: RecipeId = recipeId |
| 20 | assignment | 값을 대상에 대입합니다: RevisionIdentity = revision |
| 21 | assignment | 값을 대상에 대입합니다: _file = file |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RecipeId` · L23–23

[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.RecipeId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:432:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RecipeId` · L23–23

[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.RecipeId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:432:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RevisionIdentity` · L24–24

[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.RevisionIdentity |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:432:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RevisionIdentity` · L24–24

[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.RevisionIdentity.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:432:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetRevisionIdentity` · L26–36

[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:26–36](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L26-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.GetRevisionIdentity(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:432:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| file | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:815–815](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L815-L815) | CReviewOffsetDisplaySnapshot.GetRevisionIdentity | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8131–8131](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8131-L8131) | CReviewOffsetDisplaySnapshot.GetRevisionIdentity | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:1174–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1174-L1174) | CReviewOffsetDisplaySnapshot.GetRevisionIdentity | False |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:755–755](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L755-L755) | CReviewOffsetDisplaySnapshot.GetRevisionIdentity | False |
| [Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L40-L40) | GetRevisionIdentity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 28 | ArgumentException.ThrowIfNullOrWhiteSpace | resolved | void System.ArgumentException.ThrowIfNullOrWhiteSpace(string?, string?) |
| 29 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 30 | recipeId.Trim().Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 30 | recipeId.Trim | resolved | string string.Trim() |
| 31 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 32 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 33 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 33 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(byte[]) |
| 33 | Encoding.UTF8.GetBytes | resolved · 동적 구현 선택 가능 | byte[] System.Text.Encoding.GetBytes(string) |
| 33 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>>(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Text.Json.JsonSerializerOptions?) |
| 35 | recipeId.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 35 | recipeId.Trim | resolved | string string.Trim() |
| 35 | file.SavedAt.ToString | resolved | string System.DateTimeOffset.ToString(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentException.ThrowIfNullOrWhiteSpace(recipeId) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(file) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Trim().Equals(file.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Trim() |
| 30 | if | 조건에 따라 분기합니다: if (!recipeId.Trim().Equals(file.RecipeId, StringComparison.OrdinalIgnoreCase)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("표시할 Recipe와 저장된 Review Offset의 모델이 다릅니다.") |
| 31 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("표시할 Recipe와 저장된 Review Offset의 모델이 다릅니다."); |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(file.ContentSha256) |
| 32 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(file.ContentSha256) ? Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(JsonSerializer.Serialize(file.Rows)))) : file.ContentSha256 |
| 32 | local-declaration | 지역 변수를 선언합니다: var content = string.IsNullOrWhiteSpace(file.ContentSha256) ? Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(JsonSerializer.Serialize(file.Rows)))) : file.ContentSha256; |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: content = string.IsNullOrWhiteSpace(file.ContentSha256) ? Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(JsonSerializer.Serialize(file.Rows)))) : file.ContentSha256 |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(Encoding.UTF8.GetBytes(JsonSerializer.Serialize(file.Rows)))) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(Encoding.UTF8.GetBytes(JsonSerializer.Serialize(file.Rows))) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Encoding.UTF8.GetBytes(JsonSerializer.Serialize(file.Rows)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(file.Rows) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Trim().ToUpperInvariant() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Trim() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.SavedAt.ToString("O") |
| 35 | return | 호출자에게 값 또는 제어를 반환합니다: return recipeId.Trim().ToUpperInvariant() + "&#124;" + file.FilePath + "&#124;" + file.FileName + "&#124;" + file.SavedAt.ToString("O") + "&#124;" + content; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetRevisionIdentity"]
 N0["L30 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Create` · L38–43

[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:38–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L38-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.Create(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:432:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| file | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3428–3428](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3428-L3428) | CReviewOffsetDisplaySnapshot.Create | False |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:614–614](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L614-L614) | CReviewOffsetDisplaySnapshot.Create | False |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:761–761](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L761-L761) | CReviewOffsetDisplaySnapshot.Create | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L23-L23) | CReviewOffsetDisplaySnapshot.Create | False |
| [tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L60-L60) | CReviewOffsetDisplaySnapshot.Create | False |
| [tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L67-L67) | CReviewOffsetDisplaySnapshot.Create | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 40 | GetRevisionIdentity | resolved | string Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.GetRevisionIdentity(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:26 |
| 41 | CReviewOffsetData.FreezeRows | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.Common.Recipe.CReviewOffsetData.FreezeRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1218 |
| 41 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 42 | new | resolved | Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.CReviewOffsetDisplaySnapshot(string, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:17 |
| 42 | recipeId.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRevisionIdentity(recipeId, file) |
| 40 | local-declaration | 지역 변수를 선언합니다: var revision = GetRevisionIdentity(recipeId, file); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: revision = GetRevisionIdentity(recipeId, file) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.FreezeRows(file.Rows, string.IsNullOrEmpty(file.FilePath) ? file.FileName : file.FilePath) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(file.FilePath) |
| 41 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrEmpty(file.FilePath) ? file.FileName : file.FilePath |
| 41 | local-declaration | 지역 변수를 선언합니다: var rows = CReviewOffsetData.FreezeRows(file.Rows, string.IsNullOrEmpty(file.FilePath) ? file.FileName : file.FilePath); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: rows = CReviewOffsetData.FreezeRows(file.Rows, string.IsNullOrEmpty(file.FilePath) ? file.FileName : file.FilePath) |
| 42 | assignment | 값을 대상에 대입합니다: Rows = rows |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(recipeId.Trim(), revision, file with { Rows = rows }) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Trim() |
| 42 | return | 호출자에게 값 또는 제어를 반환합니다: return new(recipeId.Trim(), revision, file with { Rows = rows }); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyForDisplay` · L45–46

[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:45–46](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L45-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.ApplyForDisplay(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:432:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3428–3429](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3428-L3429) | CReviewOffsetDisplaySnapshot.Create(recipe.Id, reviewOffsetFile) .ApplyForDisplay | False |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:2850–2850](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L2850-L2850) | .ApplyForDisplay | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 46 | CReviewOffsetData.WithOffsets | resolved | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.WithOffsets(System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1232 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.WithOffsets(parameters, _file) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyToCopy` · L48–54

[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:48–54](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L48-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.ApplyToCopy(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:432:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L23-L23) | CReviewOffsetDisplaySnapshot.Create("QA",file).ApplyToCopy | False |
| [tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L63-L63) | snapshot.ApplyToCopy | False |
| [tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L66-L66) | snapshot.ApplyToCopy | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 50 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 51 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>, System.Collections.Generic.IEqualityComparer<string>?) |
| 52 | CReviewOffsetData.ApplyToParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.ApplyToParameters(System.Collections.Generic.IDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1268 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(parameters) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(parameters, StringComparer.OrdinalIgnoreCase) |
| 51 | local-declaration | 지역 변수를 선언합니다: var copy = new Dictionary<string, string>(parameters, StringComparer.OrdinalIgnoreCase); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: copy = new Dictionary<string, string>(parameters, StringComparer.OrdinalIgnoreCase) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(copy, _file) |
| 53 | return | 호출자에게 값 또는 제어를 반환합니다: return copy; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
