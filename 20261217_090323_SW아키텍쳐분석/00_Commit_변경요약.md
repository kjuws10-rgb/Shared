# 00. 네 커밋에서 무엇이 남았는가

최종 트리 차이는 **97개 파일, 추가 6,222행, 삭제 1,989행**입니다. 파일 14개가 생겼고 기존 83개가 바뀌었습니다. 삭제·이름 변경은 없습니다. 도입 후 되돌린 코드가 있어 커밋별 수치를 더하면 최종 차이보다 큽니다.

|커밋|파일|추가|삭제|내용|
|---|---:|---:|---:|---|
|351ef7f8|23|687|320|12.15.0 · 수동 범위 검사와 Head 미리보기, 자동 조사 설정, Default 검증 기록, 장치 대기 변경|
|a4dccb63|62|5,634|0|PR #20 · 수동 Shift 기능을 포함한 파일 묶음 추가|
|51df7f26|62|0|5,634|PR #20 되돌림 · 12.15.0과 동일한 파일 트리로 복원|
|c685e8bb|89|5,558|1,692|12.16.0 · 수동 ABS·REL, 시작 화면, 파워 기록, Jog, 파일 색인과 Review 개선 포함|

351ef7f와 51df7f2의 트리 ID가 같습니다. 따라서 중간 취소 기록만 보고 현재 기능을 판단하면 수동 Shift를 놓칠 수 있습니다. 아래 링크는 모두 마지막 커밋의 실제 파일 범위입니다.

|검토 영역|파일 수|추가 행|삭제 행|
|---|---:|---:|---:|
|Stage·Review Jog|3|283|37|
|가공 계획·실행|19|1,265|291|
|검사·보정·표시|31|1,558|727|
|설정·파일 읽기|6|300|113|
|시작·공통 화면·기록|13|677|158|
|연결·제어·상태|18|1,260|616|
|파워 측정·로그|7|879|47|

## 변경 파일 전체

검토 영역은 파일별로 한 곳에만 배치했습니다. 여러 영역을 오가는 호출 관계는 [데이터 흐름](01_데이터구조와흐름.md)과 [통합 그림](03_통합흐름도.md)에 정리했습니다.

|영역|상태|원본 파일|추가|삭제|
|---|---|---|---:|---:|
|Stage·Review Jog|수정|[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L1-L412)|127|15|
|Stage·Review Jog|수정|[Drilling.UI/Views/CManualPowerStageView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualPowerStageView.xaml#L1-L199)|44|4|
|Stage·Review Jog|수정|[Drilling.UI/Views/CManualPowerStageView.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L1-L189)|112|18|
|가공 계획·실행|수정|[Drilling.Common/Automation/CAutomationManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Automation/CAutomationManager.cs#L1-L1824)|34|4|
|가공 계획·실행|수정|[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1-L1950)|25|2|
|가공 계획·실행|추가|[Drilling.Common/Managers/CManualMofShiftOffset.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L1-L71)|71|0|
|가공 계획·실행|추가|[Drilling.Common/Recipe/CManualShiftOffsetState.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L1-L128)|128|0|
|가공 계획·실행|추가|[Drilling.Common/Recipe/CRecipeId.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CRecipeId.cs#L1-L11)|11|0|
|가공 계획·실행|수정|[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1-L1528)|169|95|
|가공 계획·실행|수정|[Drilling.Common/Station/CStationManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationManager.cs#L1-L585)|4|1|
|가공 계획·실행|수정|[Drilling.Common/Station/CStationProcess.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L1-L6708)|95|45|
|가공 계획·실행|수정|[Drilling.File/Script/CAutomation1ScriptFile.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/Script/CAutomation1ScriptFile.cs#L1-L2524)|83|14|
|가공 계획·실행|추가|[Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs#L1-L79)|79|0|
|가공 계획·실행|수정|[Drilling.UI/Menu/Menus/CMenuMain.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMain.cs#L1-L4408)|16|5|
|가공 계획·실행|수정|[Drilling.UI/Menu/Menus/CMenuManual.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L1-L8830)|93|31|
|가공 계획·실행|수정|[Drilling.UI/Menu/Menus/CMenuRecipe.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L1-L4895)|121|62|
|가공 계획·실행|수정|[Drilling.UI/Popup/CRecipeConfirmDialog.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CRecipeConfirmDialog.xaml.cs#L1-L306)|30|0|
|가공 계획·실행|수정|[Drilling.UI/Popup/CShiftOffsetDialog.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CShiftOffsetDialog.xaml#L1-L261)|29|6|
|가공 계획·실행|수정|[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L1-L520)|251|20|
|가공 계획·실행|수정|[Drilling.UI/Views/CMainView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CMainView.xaml#L1-L824)|8|1|
|가공 계획·실행|수정|[Drilling.UI/Views/CManualMofStageView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualMofStageView.xaml#L1-L175)|9|1|
|가공 계획·실행|수정|[Drilling.UI/Views/CManualView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualView.xaml#L1-L1759)|9|4|
|검사·보정·표시|추가|[Drilling.Common/Recipe/CReviewOffsetIndex.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L1-L80)|80|0|
|검사·보정·표시|수정|[Drilling.Common/Review/CReviewManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CReviewManager.cs#L1-L4686)|69|27|
|검사·보정·표시|수정|[Drilling.Common/Review/CZeroDefenceRecipePlan.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L1-L372)|54|10|
|검사·보정·표시|수정|[Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1-L2111)|55|26|
|검사·보정·표시|수정|[Drilling.File/Correction/CAlignOffsetLogFile.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/Correction/CAlignOffsetLogFile.cs#L1-L205)|47|14|
|검사·보정·표시|수정|[Drilling.File/ReviewOffset/CReviewOffsetFile.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1-L1104)|58|41|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L1-L536)|38|96|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CManualInspectionBackend.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1-L1497)|204|165|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CManualInspectionController.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1-L2022)|157|24|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L1-L56)|33|1|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L1-L794)|2|2|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L1-L704)|56|3|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CMenuCorrection.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L1-L8764)|231|143|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L1-L268)|1|1|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L1-L426)|91|27|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CMenuReview.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.cs#L1-L6183)|21|15|
|검사·보정·표시|수정|[Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L1-L55)|5|2|
|검사·보정·표시|수정|[Drilling.UI/Popup/CAutoReviewMonitorDialog.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CAutoReviewMonitorDialog.xaml#L1-L128)|4|2|
|검사·보정·표시|수정|[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml#L1-L230)|15|5|
|검사·보정·표시|수정|[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml#L1-L117)|11|5|
|검사·보정·표시|수정|[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L1-L76)|26|4|
|검사·보정·표시|수정|[Drilling.UI/Views/CCorrectionView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CCorrectionView.xaml#L1-L916)|14|0|
|검사·보정·표시|수정|[Drilling.UI/Views/CFineCorrectionView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CFineCorrectionView.xaml#L1-L162)|6|4|
|검사·보정·표시|수정|[Drilling.UI/Views/CManualInspectionMapControl.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionMapControl.cs#L1-L2016)|69|18|
|검사·보정·표시|수정|[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L1-L265)|6|2|
|검사·보정·표시|수정|[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L1-L246)|2|0|
|검사·보정·표시|수정|[Drilling.UI/Views/CManualInspectionSampleView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml#L1-L889)|24|15|
|검사·보정·표시|수정|[Drilling.UI/Views/CManualInspectionSampleView.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1-L1835)|138|45|
|검사·보정·표시|수정|[Drilling.UI/Views/CManualInspectionUiContract.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionUiContract.cs#L1-L324)|2|0|
|검사·보정·표시|수정|[Drilling.UI/Views/CReviewView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CReviewView.xaml#L1-L2131)|33|26|
|검사·보정·표시|수정|[Drilling.UI/Views/CSimpleCorrectionView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CSimpleCorrectionView.xaml#L1-L373)|6|4|
|설정·파일 읽기|수정|[Drilling.Common/Managers/CSettingManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CSettingManager.cs#L1-L292)|25|30|
|설정·파일 읽기|수정|[Drilling.File/JHMI/CConfigStructureFile.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/JHMI/CConfigStructureFile.cs#L1-L473)|3|0|
|설정·파일 읽기|수정|[Drilling.File/JHMI/CSettingFile.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/JHMI/CSettingFile.cs#L1-L670)|80|18|
|설정·파일 읽기|수정|[Drilling.File/Parser/CCsvParser.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/Parser/CCsvParser.cs#L1-L553)|77|1|
|설정·파일 읽기|수정|[Drilling.UI/Menu/Menus/CMenuSetting.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuSetting.cs#L1-L1727)|97|60|
|설정·파일 읽기|수정|[Drilling.UI/Views/CSettingView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CSettingView.xaml#L1-L844)|18|4|
|시작·공통 화면·기록|수정|[Drilling.Common/Log/CLogManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Log/CLogManager.cs#L1-L1568)|6|2|
|시작·공통 화면·기록|수정|[Drilling.UI/CApp.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CApp.xaml.cs#L1-L301)|54|6|
|시작·공통 화면·기록|수정|[Drilling.UI/CAppStartup.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CAppStartup.cs#L1-L214)|48|6|
|시작·공통 화면·기록|수정|[Drilling.UI/CRootView.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L1-L3472)|268|138|
|시작·공통 화면·기록|추가|[Drilling.UI/CStartupProgress.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CStartupProgress.cs#L1-L101)|101|0|
|시작·공통 화면·기록|수정|[Drilling.UI/Drilling.UI.csproj](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Drilling.UI.csproj#L1-L26)|1|1|
|시작·공통 화면·기록|수정|[Drilling.UI/Menu/CBindingBase.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/CBindingBase.cs#L1-L3192)|16|0|
|시작·공통 화면·기록|추가|[Drilling.UI/Popup/CStartupProgressWindow.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml#L1-L92)|92|0|
|시작·공통 화면·기록|추가|[Drilling.UI/Popup/CStartupProgressWindow.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CStartupProgressWindow.xaml.cs#L1-L74)|74|0|
|시작·공통 화면·기록|수정|[Drilling.UI/Popup/CValueInputDialog.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L1-L268)|10|2|
|시작·공통 화면·기록|수정|[Drilling.UI/Themes/ThemeDark.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Themes/ThemeDark.xaml#L1-L50)|1|0|
|시작·공통 화면·기록|수정|[Drilling.UI/Themes/ThemeLight.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Themes/ThemeLight.xaml#L1-L50)|1|0|
|시작·공통 화면·기록|수정|[Drilling.UI/Views/CDefaultOffsetView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CDefaultOffsetView.xaml#L1-L248)|5|3|
|연결·제어·상태|수정|[Drilling.Common/Alarm/CAlarmManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Alarm/CAlarmManager.cs#L1-L730)|47|10|
|연결·제어·상태|수정|[Drilling.Common/InterLock/CInterLockManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/InterLock/CInterLockManager.cs#L1-L360)|80|0|
|연결·제어·상태|수정|[Drilling.Common/Interface/CInterfaceManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/CInterfaceManager.cs#L1-L3754)|12|0|
|연결·제어·상태|수정|[Drilling.Common/Interface/Melsec/CMelsec.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Melsec/CMelsec.cs#L1-L3396)|67|25|
|연결·제어·상태|수정|[Drilling.Common/Interface/Serial/CBeamExpander.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Serial/CBeamExpander.cs#L1-L500)|108|83|
|연결·제어·상태|수정|[Drilling.Common/Interface/Vision/CVisionComm.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Vision/CVisionComm.cs#L1-L1002)|25|22|
|연결·제어·상태|추가|[Drilling.Common/Managers/CTiltOperationPassword.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CTiltOperationPassword.cs#L1-L10)|10|0|
|연결·제어·상태|수정|[Drilling.Common/Motion/CMotionManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1-L1849)|29|4|
|연결·제어·상태|수정|[Drilling.Common/Motion/XPS/CXpsComm.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L1-L845)|307|91|
|연결·제어·상태|수정|[Drilling.Common/Motion/XPS/CXpsMotion.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L1-L131)|10|4|
|연결·제어·상태|추가|[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L1-L140)|140|0|
|연결·제어·상태|수정|[Drilling.UI/Menu/Menus/CMenuMonitor.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1-L8226)|324|184|
|연결·제어·상태|수정|[Drilling.UI/Popup/CPasswordInputDialog.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml#L1-L56)|2|1|
|연결·제어·상태|수정|[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L1-L122)|15|1|
|연결·제어·상태|수정|[Drilling.UI/Views/CMonitorView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CMonitorView.xaml#L1-L3925)|24|15|
|연결·제어·상태|수정|[Drilling.UI/Views/CMonitorView.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CMonitorView.xaml.cs#L1-L615)|13|1|
|연결·제어·상태|수정|[Drilling.UI/Views/CPicoMotorMonitorView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CPicoMotorMonitorView.xaml#L1-L763)|37|173|
|연결·제어·상태|수정|[Drilling.UI/Views/CPicoMotorMonitorView.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CPicoMotorMonitorView.xaml.cs#L1-L176)|10|2|
|파워 측정·로그|추가|[Drilling.Common/Interface/CPowerMeasureEvidence.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L1-L152)|152|0|
|파워 측정·로그|추가|[Drilling.Common/Interface/CPowerMeasureReport.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/CPowerMeasureReport.cs#L1-L29)|29|0|
|파워 측정·로그|수정|[Drilling.Common/Interface/CPowerMeasureRun.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/CPowerMeasureRun.cs#L1-L520)|121|19|
|파워 측정·로그|수정|[Drilling.Common/Interface/CPowerMeasureService.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/CPowerMeasureService.cs#L1-L435)|106|20|
|파워 측정·로그|수정|[Drilling.File/PowerTable/CPowerTableFile.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L1-L256)|18|8|
|파워 측정·로그|추가|[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L1-L338)|338|0|
|파워 측정·로그|추가|[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L1-L115)|115|0|
