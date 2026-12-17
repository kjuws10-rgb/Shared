# A3 가공·Review 변경 분석 · Ver 12.16.0

- 원본 저장소: https://github.com/kjuws10-rgb/A3Drilling.git
- 분석 브랜치: master
- 원본 최신 Commit: c685e8bb1d4a6561222c2760cabffde8882a1e21
- 비교 기준 Commit: 9864b096b93ac57652014d5b64393d6f3bd50097
- 실행 시각: 2026-12-17 09:03:23 Asia/Seoul
- 문서 버전: 12.17.0

**자동 가공에서 기존 파일을 다시 쓸 때는 생성 당시의 Shift를 먼저 확인해야 합니다.** 수동 MAIN START와 자동 준비가 같은 저장 위치를 사용합니다. 자동 새 계획은 Shift가 0이어도 준비 단계를 생략하면 이전 파일의 좌표가 남을 수 있습니다. 실제 발생 여부는 해당 실행 기록과 파일로 확인해야 합니다.

![가공·검사·저장 경로](diagrams/integrated-flow.svg)

|우선 확인할 항목|이번 버전에서 확인한 동작|
|---|---|
|수동 Shift|ABS는 매번 입력값만 적용합니다. REL은 같은 레시피의 직전 완료값에 더합니다. Shift로 Head 경계를 넘을 때 Review의 담당 Head를 별도로 대조합니다.|
|최종 Review Offset|측정 결과, 모델에 저장한 보정, 이미 만든 가공 파일은 갱신 시점이 다릅니다. 파일명과 저장 시각을 유지한 외부 교체를 점검합니다.|
|파워·장치|수동·자동·Monitor의 기록이 PowerCorrection.log에 모입니다. 개별 Head 성공, 전체 Recipe 저장, 장치 연결 완료를 분리해 봅니다.|

## 읽는 순서

1. [변경 이력과 97개 파일](00_Commit_변경요약.md)
2. [설계점이 제품 이력으로 이어지는 과정](01_데이터구조와흐름.md)
3. [가공과 Review의 영향 및 교차 시험안](02_가공_Review_영향.md)
4. [통합 흐름도와 호출 근거](03_통합흐름도.md)
5. [위험도별 발견사항과 확인 순서](04_위험도별발견사항.md)
6. [빌드와 검증 결과](05_근거와검증.md)

[코드 레퍼런스](../A3%20LD%20Code%20Ref/README.md) · [수동 Shift](../A3%20LD%20Code%20Ref/manual/architecture/12-16-process.md) · [Review 저장](../A3%20LD%20Code%20Ref/manual/review/12-16-review.md) · [시작과 파워 보정](../A3%20LD%20Code%20Ref/manual/architecture/12-16-runtime.md)

기준은 직전 분석 20261211_090005과 코드 레퍼런스의 검증 완료 기록에서 각각 확인했습니다. 이번 범위는 정적 검토, 문서 검증과 별도 사본의 Debug 컴파일입니다. 설비 동작과 실측 정확도는 검증하지 않았습니다.
