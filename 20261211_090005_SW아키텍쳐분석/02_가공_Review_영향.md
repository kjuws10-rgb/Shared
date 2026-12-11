# 가공·Review 영향

| 영역 | 이번 영향 | 확인해야 할 연결 |
| --- | --- | --- |
| 가공/Review Recipe·JHMI·Recipe CSV | 관련 정의·CSV parser 변경 없음 | 외부 Config 배포와 선택 Recipe 일치 필요 |
| Cell/Model/Shot/Beam 좌표 | 좌표식·Head 선택식 변경 없음 | UI 결과는 Cell/Shot/Head 식별자로 계획과 매칭 |
| Head 배정·스캐너 축 | 배정식은 유지, 연결 시 사용 Head의 축 이름 검증 추가 | 같은 컨트롤러로 묶인 다른 사용 Head 설정도 함께 확인 |
| Masking·Review Plan·Sampling | 계산 규칙 파일 변경 없음 | 직접 검사점과 보간으로 얻은 점은 동일한 의미가 아님 |
| Vision 측정 | packet/timeout/flip 규칙 변경 없음 | Find Mark는 현 위치 검사이며 선택점으로 이동하는 동작 아님 |
| 검사 이동·촬영 방식 | ROUGH/SELECT SHOT은 PtoP, SELECT LINE은 Flying으로 선택 제한; FINE 진입 시 Flying 기본 | Direct/Rough/Fine 보정 계산 방식과 별개 UI 조건 |
| ReviewResult | 기존 저장 포맷 유지, 편집/복사/재검사 게이트 강화 | X/Y복사 판정 승계, NG 재검 전체 미반영 |
| Correction Offset | 자동 preview와 실제 적용의 수명/확인 UI 변경 | native 방식 고정, 교체/누적 선택·기존 final writer |
| Monitor·스크립트 생성 | 소비 코드 변경 없음 | 저장 후 기존 갱신 경로를 이용하고 다음 DoReady에서 새 좌표/Script 준비, live preview 자체는 전파하지 않음 |
| Product | Product 연결/상태 저장 변경 없음 | 현재 Recipe/Run 검증은 유지, Recipe 자동 전환을 추가한 변경 아님 |

## 저장/전송/표시 구분

```mermaid
flowchart LR
  R[Recipe와 전체 Shot 계획] --> V[Vision 검사 결과]
  V --> E[직접 검사점 수정·복사]
  E --> C[결과 종류에 맞춘 계산]
  C --> P[지도 미리보기]
  C --> Q[교체·누적 후보]
  Q --> A[사용자 적용 확인]
  A --> F[기존 최종 Review 파일 저장]
  F --> M[공유 좌표·Monitor·스크립트 소비]
  P -. 표시만 .-> UI[2D 화면]
```

## 작업 순서별 현장 확인

1. 동일 Recipe의 Direct/Rough/Fine 완료 결과를 각각 불러와 native 방식이 맞고 단위가 1,000배 바뀌지 않는지 확인합니다.
2. 직접 검사점과 보간점을 섞어 선택해 수정/복사/재검사가 거부되는 범위를 확인합니다. 계산점까지 유효 편차로 보여도 직접 검사 이력을 뜻하지 않습니다.
3. 후보만 표시한 상태에서는 최종 파일·Monitor·가공 스크립트 값이 바뀌지 않아야 합니다. 적용 후에는 저장된 최종 CSV와 갱신된 Monitor/다음 DoReady로 새로 만든 Script의 같은 키 값을 비교합니다. 이미 만든 Script를 화면 변경만으로 다시 쓴다는 뜻은 아닙니다.
4. 재검사 도중 하나의 NG·사용자 중지·저장 후 재열기 실패를 구분해 화면과 결과 이력을 확인합니다. 현 위치 Find Mark는 실제 선택점 위치인지 작업자가 먼저 확인해야 합니다.
5. 축 이름 대소문자·사용 Head/축·컨트롤러 번호와 실제 장비 구성을 대조합니다. 축을 임의로 이름만 바꾸어 연결을 우회하지 않습니다.

현재 source 정적 추적은 위 연결을 확인하지만 실기판·설비 동작 검증을 대신하지 않습니다. 근거: [재검사 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L180-L358), [화면 전용·저장 전용 미리보기](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L45-L122), [검사 이동·촬영 방식 선택](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L917-L929), [보정 후보와 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L70-L93), [최종 Review 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2474-L2535), [준비된 가공 모델의 보정 최신성 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Station/CStationProcess.cs#L1579-L1605), [컨트롤러 축명 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L11-L32).
