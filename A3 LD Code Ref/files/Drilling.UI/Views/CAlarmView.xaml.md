# Drilling.UI/Views/CAlarmView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | fc2c79f4b3e504ec268426d9adf0807085310073582ed7f752fe94216b9e64bd |
| 파일 분류 | code |
| 원본 크기/행 | 26,516 bytes / 295 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CAlarmView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/6df2419ab0cb75fee85d.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CAlarmView.xaml.cs |
| 이름 있는 요소 | AlarmTabs, PART_SelectedContentHost, CurrentAlarmGrid, AlarmFromTime, AlarmThroughTime, AlarmLast24Hours, AlarmHistoryGrid, AlarmHourView, AlarmCodeView, AlarmTrend, TrendRow, CauseRow, BarRow, TrendLabelColumn, AlarmListGrid |
| 이벤트 개수 | 0 |
| Binding 표현 개수 | 70 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| AlarmTabs | L119–119 |
| PART_SelectedContentHost | L127–127 |
| CurrentAlarmGrid | L149–149 |
| AlarmFromTime | L175–175 |
| AlarmThroughTime | L180–180 |
| AlarmLast24Hours | L184–184 |
| AlarmHistoryGrid | L198–198 |
| AlarmHourView | L223–223 |
| AlarmCodeView | L224–224 |
| AlarmTrend | L231–231 |
| TrendRow | L233–233 |
| CauseRow | L234–234 |
| BarRow | L234–234 |
| TrendLabelColumn | L235–235 |
| AlarmListGrid | L278–278 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding CanEdit} | L25–25 |
| {Binding IsHourView} | L28–28 |
| {Binding IsCodeView} | L34–34 |
| {Binding} | L85–85 |
| {Binding Text, RelativeSource={RelativeSource Self}} | L94–94 |
| {Binding Level} | L102–102 |
| {Binding Level} | L103–103 |
| {Binding CurrentScreen.IsAlarmLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L117–117 |
| {Binding CurrentScreen.Alarm.SelectedTabIndex, Mode=TwoWay} | L119–119 |
| {Binding CurrentScreen.Alarm.AlarmResetCommand} | L138–138 |
| {Binding CurrentScreen.Alarm.BuzzerOffCommand} | L140–140 |
| {Binding CurrentScreen.Alarm.LogError} | L144–144 |
| {Binding CurrentScreen.Alarm.LogError} | L146–146 |
| {Binding CurrentScreen.Alarm.CurrentAlarmRows} | L149–149 |
| {Binding No} | L151–151 |
| {Binding Code} | L152–152 |
| {Binding Level} | L153–153 |
| {Binding Group} | L154–154 |
| {Binding Cause} | L155–155 |
| {Binding Action} | L156–156 |
| {Binding Time} | L157–157 |
| {Binding CurrentScreen.Alarm.CurrentAlarmRows.Count} | L163–163 |
| {Binding CurrentScreen.Alarm.HistoryPanel} | L170–170 |
| {Binding From} | L174–174 |
| {Binding CanEdit} | L174–174 |
| {Binding FromTime, UpdateSourceTrigger=PropertyChanged} | L175–175 |
| {Binding CanEdit} | L176–176 |
| {Binding Through} | L179–179 |
| {Binding CanEdit} | L179–179 |
| {Binding ThroughTime, UpdateSourceTrigger=PropertyChanged} | L180–180 |
| {Binding CanEdit} | L181–181 |
| {Binding SearchCommand} | L183–183 |
| {Binding Last24HoursCommand} | L184–184 |
| {Binding Status} | L187–187 |
| {Binding CauseAnalysisCommand} | L194–194 |
| {Binding Rows} | L198–198 |
| {Binding SelectedRow, Mode=TwoWay} | L199–199 |
| {Binding No} | L201–201 |
| {Binding Time} | L202–202 |
| {Binding Code} | L203–203 |
| {Binding Level} | L204–204 |
| {Binding Group} | L205–205 |
| {Binding Cause} | L206–206 |
| {Binding Solution} | L207–207 |
| {Binding EmptyMessage} | L210–210 |
| {Binding Rows.Count} | L213–213 |
| {Binding HourViewCommand} | L223–223 |
| {Binding CodeViewCommand} | L224–224 |
| {Binding Bars} | L231–231 |
| {Binding Detail} | L233–233 |
| {Binding Label} | L236–236 |
| {Binding Cause} | L237–237 |
| {Binding FilledWidth} | L240–240 |
| {Binding EmptyWidth} | L240–240 |
| {Binding Count, StringFormat={}{0:N0}} | L243–243 |
| {Binding IsHourly} | L245–245 |
| {Binding Bars.Count} | L257–257 |
| {Binding TrendCaption} | L262–262 |
| {Binding CurrentScreen.Alarm.ListPanel} | L269–269 |
| {Binding Status} | L273–273 |
| {Binding Status} | L275–275 |
| {Binding Rows} | L278–278 |
| {Binding No} | L280–280 |
| {Binding Code} | L281–281 |
| {Binding Group} | L282–282 |
| {Binding Id} | L283–283 |
| {Binding Level} | L284–284 |
| {Binding Cause} | L285–285 |
| {Binding Solution} | L286–286 |
| {Binding CimAddress} | L287–287 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CAlarmView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
