# 코드 레퍼런스 변경 이력

## 2026-12-19 · 12.19.0 · 장치 응답과 수동 가공·검사

원본 543678f2c0c5632cfffefca3a42214eb50f93a8c → f5126ea4caf51660a4c20e40aceaacddb32e705d, Ver 12.18.0. 커밋 1개, 파일 10개의 변경을 반영했습니다. 레이저 송신과 실제 발진 응답, BET의 초기화 확인과 이동 판정, XPS 해제와 Pico 정지 실패를 구분했습니다. CurPos 위치 확인과 이전 레시피의 늦은 조회 결과 처리도 설명했습니다.

[장치 통신](manual/architecture/12-18-devices.md) · [검사·모니터 갱신](manual/architecture/12-18-monitor.md) · [검증 기록](validation/README.md)

원본 879개 파일의 문서와 오프라인 자료를 갱신했습니다. 직전 검증 기록은 history에 기존 Git 바이트를 유지해 보관했습니다.

## 2026-12-18 · 12.18.0 · 보조축과 MELSEC 조회

원본 c685e8bb1d4a6561222c2760cabffde8882a1e21 → 543678f2c0c5632cfffefca3a42214eb50f93a8c, Ver 12.17.0. 한 커밋에서 13개 파일이 바뀌었습니다. 수동 AUX의 설정 대조, 축 단위 진행과 부분 중지, 가공 준비에서의 재확인, Monitor의 조회 범위와 쓰기 이후의 현재값을 추적했습니다.

[수동 AUX ZERO SET](manual/architecture/12-17-aux-zero.md) · [MELSEC 조회](manual/architecture/12-17-monitor.md) · [검증 기록](validation/README.md)

원본 879개 파일을 기준으로 설명과 오프라인 자료를 다시 생성했습니다. 직전 검증 기록은 history에 원래 바이트로 보존합니다.

## 2026-12-17 · 12.17.0 · 가공 좌표, 검사 결과, 파워 기록

원본 9864b096b93ac57652014d5b64393d6f3bd50097 → c685e8bb1d4a6561222c2760cabffde8882a1e21, Ver 12.16.0. 4개 커밋과 97개 변경 파일을 확인했습니다. 수동 Shift 확정과 자동 가공의 파일 재사용, 최종 보정 파일의 읽기·표시·가공 준비, 기동 시점과 장치별 응답, 파워 로그를 추적했습니다.

[수동 Shift](manual/architecture/12-16-process.md) · [Review 보정](manual/review/12-16-review.md) · [시작과 파워](manual/architecture/12-16-runtime.md) · [검증](validation/README.md)

전체 문서를 다시 생성했습니다. 직전 검증 파일은 history에 원본 바이트로 보존했습니다. 이번 버전의 증거는 manifest와 검증 목차에서 연결된 항목을 사용합니다.

## 2026-12-11 · 12.11.1 · 검사 결과 편집·자동 예고·연결 축 검증

원본 `c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9` → `9864b096b93ac57652014d5b64393d6f3bd50097`(Ver12.9.0),1Commit·24파일(+710/-347,신규2)을 반영했습니다. 직접 검사점 작업 gate, native 방식 자동 계산, live/saved preview 분리, X/Y복사 판정 승계, 재검사 NG 전체 미반영, 적용 진행 창, Automation1 실제 축명 검증·서버 peer 상태를 추적했습니다. 좌표식/Mask·CSV writer·Product 계약은 이번 diff에서 바뀌지 않았습니다.

현재 전 파일/타입/멤버/annotation/RAG를 재생성하고 수동 상세장·그림을 갱신했습니다. 생성기12.02.0 회귀29/17과 전수 문서 검증, 별도 검증 Clone의 제품 Debug 빌드를 구분합니다. 실기판·장비 프로그램·벤더 SDK·AeroScript 실행은 하지 않았습니다. 미병합 파워 로그 feature는 포함하지 않습니다. 이전 검증은 history에 원래 바이트로 보존합니다.


## 2026-12-08 · 12.08.0 · 외부 환경과 Fine 경계

원본 `1ae1e0ec14397888be6f3d084c575f7c210c34af` → `c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9`(Ver12.7.0),1Commit·3,036경로(D3,005/M29/A2)를 반영했습니다. Config280/Data2,725경로의 추적 삭제와 외부 A3_LD_ENV_ROOT, 연결/Offline/알람 스냅샷, Fine의 마스킹 없는 행 선택·논리 열·범위 밖 끝점 유지 조건을 추적했습니다. 새 checkout에는 필수 설정 파일이 없으며 별도 환경 구성이 필요합니다.

현재 추적860파일·C#274·타입1,219·명시적 멤버20,330·호출72,979를 재생성했습니다. 도구12.02.0은 변경 없이 재사용합니다. 순수 계산20/20과 추출기29/29·Python17/17 및 전체 문서 검증을 구분하며 설비 정식 빌드·실행은 not_run입니다. 90도 회전의 global Y 중복 제한과 별도 Workspace의 X fallback은 미해결 조건으로 명시합니다. 삭제된 운영 레코드나 외부 환경을 Shared에 복제하지 않았습니다. 이전 증거는 history에 원래 Git 바이트로 보존합니다.


## 2026-12-04 · 12.04.0 · 표시 캐시와 최종 보정의 경계

원본 `20f78e62955134bfb69f97bca39bf93ccfaaa30f` → `1ae1e0ec14397888be6f3d084c575f7c210c34af`(Ver2026.12.3.0), 1Commit·243경로를 반영했습니다. 표시용 Offset 읽기, Monitor 계획/선택 문맥, Map 배경/overlay, Sample 가시성, typed 이벤트를 추적했습니다. 공통 설계/Head/Mask/Review 산식은 변경 없지만 Recipe의 Align Offset42,802값 변경은 별도로 기록했습니다. 실측 레코드는 복제하지 않습니다.

추적3,863파일·C#273의 전체 타입/명시적 멤버/호출과 원문 annotation/RAG를 재생성했습니다. 변경 없는 도구12.02.0을 재사용하고 문서12.04.0과 구분합니다. 이전 검증은 history에 원래 Git 바이트로 보존하며 새 부분분석/문서검증과 설비 정식 build/실행 not_run을 구분합니다. 모델 학습·정확도 인증이 아닙니다.


## 2026-12-02 · 12.02.0 · Manual Inspection과 최종 Review 보정

원본 `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4` → `20f78e62955134bfb69f97bca39bf93ccfaaa30f`(Ver2026.11.30.0), 1 Commit·1,381경로를 반영했습니다. 현재 INSPECTION의 SAMPLE/provider 경로(갱신 F=Δ / 누적 F=B+Δ)와 별도 Controller API를 구분했습니다. 결과 편차·최종CSV·초기화 상태·Monitor/Recipe overlay·Station 재준비와 Fine 좌표를 추적했습니다. 활성 APPLY의 한계검사 연결 공백, INIT 저장 후 무효화의 부분 성공 가능성 등 확인 과제는 상세장에 남았습니다. 원본 프로그램은 수정하지 않았습니다.

3,638추적파일과 C#273파일의 타입1,215·명시적멤버20,222·호출72,714를 전수 분류합니다. 추출기/생성기/검증기12.02.0은 파일+구문 위치 기반 선언ID, 프로젝트 혼합의 후보 처리, Python/HTML 원문 인식, 생성 docs의 선택 검색 분리를 보완했습니다. 운영CSV/DataJSON은 schema-only이고 DLL은 메타데이터뿐입니다. 이전 검증은 원래 Git 바이트로 history에 보존합니다. 문서 추출 진단·합성 Core300 PASS·Controller stub 컴파일 실패·장비 정식 빌드 미실행을 구분합니다. 모델 학습이나 Codex 동급 성능 검증은 아닙니다.


## 2026-11-25 · Stage Glass Data·Product 필드 분리

원본 master `334b3599651b2e8e0181fd4459bafaf3cddafff3` → `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4`의1 Commit·1,603파일변경을반영했습니다. Stage43필드/44map·WF600~WF767, Monitor의원본선택과Product생성, Host JUDGEMENT/내부 PRODUCT_RESULT분리·구형읽기호환을추적했습니다. PPID수신은Recipe자동전환/AutoJobChange가아닙니다. 좌표수식소스diff와달리Recipe의Align보정/허용값/Count·Setting실행옵션과추가ReviewOffset파일은실제공정입력에영향을줍니다. 실제운영CSV/세션JSON값은복제하지않고정의/구조만제공합니다. 생성AeroScript는미실행상태의원문해설과선택RAG로유지합니다.

전체코드/자료를빠짐없이분류하고영향받는manual상세장·그림및새10장을갱신했습니다. 도구1.1.5/검증1.1.4는Data JSON을schema-only로보호하고대용량선택Markdown을8MB전송조각으로나눕니다. 내용을생략하거나검색자료갱신을모델학습으로주장하지않습니다. 과거검증은원래Git바이트로history에보존합니다.


## 2026-11-21 · 누락 Log 구현 추적 복원

원본 master `28764c91d521777b8ee068dd7aaf2d3902ce9fe2` → `334b3599651b2e8e0181fd4459bafaf3cddafff3`의1 Commit·CLogManager.cs1파일/+1,562행을반영했습니다. 기존 호출자가 참조하던 로그·PM이력·파일범위/뷰어·한국어시퀀스 설명의 원본을 추적했습니다. 가공/Review/좌표 보정 수식과 Recipe CSV diff는 없습니다. 새09로그 상세장과 영향받는 기존 상세장·그림, 전체 파일/멤버·annotation·검색 자료를 현재Commit으로 갱신했습니다. 로그 빈필드/escape 왕복·민감 Setting값·큐유실/종료·PM재시작은 별도 근거와 한계를 구분합니다. 실제 운영 로그/측정레코드는 복제하지 않습니다.


## 2026-11-20 · Ver11.19.0

- 원본 `96e22cd0 → 28764c91`, 11.18/11.19 두 Commit·89경로를 분석했습니다. AK Margin의 공통 Setting 이전과 좌표 소비 기준, Review RUN/RESULT·직접 행 보정·EDITED/RETAINED 결과·날짜 전체의 적용 이력, 원측정 저장 정밀도, AUTO INIT·PM 수명/이력 경계를 추적했습니다.
- 전체 699파일·C#157·931타입·16,360멤버·42,608호출로 갱신하고, 수동 상세장15개와 그림을 현재 소스에 맞췄습니다. 운영 CSV는 실제 행을 복제하지 않고 스키마·소비 관계만 제공합니다.
- 문서 도구의 새 PM PasswordChanged 이벤트 누락과 일부 tilde 코드 블록의 HTML 표시를 수정했습니다. 추출기1.0.3은 유지하며 최종 생성기·검증기 버전과 회귀 결과는 manifest와 validation에서 확인합니다. 별도 순수 코드 시험 Margin34/Review23은 장비 실행과 구분합니다.
- 기존 수동 해설·CHANGELOG·검증 이력과 다른 Shared 파일을 보존합니다. 이번 갱신은 정식 장비 빌드·실기·모델 학습 합격을 뜻하지 않습니다.

## 2026-11-18 · Ver11.17.0

- 기준 dfa5920e6301d9ec4b0eab1452ae59521aafc986 → 96e22cd027c84bf302b23f2949b98985d7f301bb. 2 Commit·83변경경로, 전체668파일·156C#·923타입·16,191멤버·42,161호출로 갱신했습니다.
- Review L1~4 임계/색상, Shot별 Beam 지정·단일지도, Head별 DOE_EXIST의 Default1/격자 검사와 로그 열을 생산자·소비자·저장으로 추적했습니다. 기존 Fine·RETAINED·Product 경계는 새 변경과 분리했습니다.
- 수동 상세장15개와 그림을 최신 원문·줄에 맞췄고 누락된 offline-studio 검색 생성물을 최신source로 복구했습니다. 개인자료·CSV 실제행은 복제하지 않았습니다.
- 생성기1.1.2/검증기1.1.1은 XAML 누락15이벤트를 복구하고 독립 XML/handler 검증 및 입력/출력 중첩 경로 차단을 추가했습니다. .NET18·Python9도구 회귀 통과이며 설비 빌드/실행과 다릅니다.
- 이전 manual/CHANGELOG·검증 이력과 다른 Shared 산출물은 보존합니다. 실제 장비·SDK·AeroScript 실행과 모델 가중치 학습은 미실행입니다.


## 2026-11-16 · Ver11.13.0

- 기준 5aee8e58439c9b455cae7c9593c9be986c3e682e → dfa5920e6301d9ec4b0eab1452ae59521aafc986. 610파일·153C#·914타입·15,910멤버·41,238호출로 갱신했습니다.
- manual15장/그림과 새 알람장을 갱신했습니다. 추출기1.0.3/생성기·검증기1.1.0의 선언·XAML·라우팅·민감값 회귀를 보완했습니다.
- 문서 LF 후처리는 생성기1.1.1과 물리 CRLF 회귀검사로 보완했습니다. 원본수정·설비실행·가중치학습없음. 이전 검증JSON은 validation/history에 그대로 보존합니다.


## 2026-11-13 · 초안 1.0

- 기준: A3Drilling/master `5aee8e58439c9b455cae7c9593c9be986c3e682e`.
- Git 추적 571개 파일을 빠짐없이 분류해 개별 설명·그림·HTML 목차를 작성했습니다. C# 148개, 타입 876개, 멤버 15,282개, 호출 구문 39,483개를 추출했습니다.
- 14개 핵심 상세장으로 시작·Recipe/Setting/JHMI·좌표/Script/MOF·Product/Station·장치/통신·동시성/로그·변경 영향·Review/Vision/Masking/Offset/Revision/Default/Align을 연결했습니다.
- 원본 수정 없이 전체 대상 소스 행의 문서용 주석 해설본, 원본 Commit/SHA/줄 범위가 있는 Offline Studio 검색 자료를 제공합니다. SDK DLL은 메타데이터만, 운영 CSV는 스키마만 제공합니다.
- 교차검증 중 동명 로컬 함수 ID 충돌을 수정했고 모든 멤버를 고유하게 연결했습니다. AUTO Stage 요청과 MAIN START의 진입점/Shift 조건, IOF 입력 타입, Rollback history 복구의 근거 범위를 정정했습니다.
- 기존 최신 아키텍처 보고서와 원본 Commit이 같아 같은 내용의 날짜 폴더를 추가하지 않았습니다. [현재 아키텍처 기준 보고서](https://github.com/kjuws10-rgb/Shared/blob/beec14e81d6a6ce91381bbca776dcf589aadfc75/20261112_085708_SW아키텍쳐분석/README.md)를 함께 참고하세요.
- 기존 예약의 매일 오전 9시(Asia/Seoul) 확인을 유지하며 새 코드가 확인되면 아키텍처와 이 폴더를 함께 갱신합니다. 소스/산출물이 같으면 시각만 바꾸는 Commit은 만들지 않습니다.

이 초안은 자동 구문/부분 의미 추출과 별도 정적 소스 추적의 조합입니다. 모든 파일에 문서가 있다는 사실을 모든 런타임·물리 의미의 확정이나 설비 실가공 검증으로 확장하지 않습니다. 장비 프로그램의 빌드·실행·축 이동은 이번 문서 작성에서 수행하지 않았습니다.
