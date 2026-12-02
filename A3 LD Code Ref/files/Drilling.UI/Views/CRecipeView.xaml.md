# Drilling.UI/Views/CRecipeView.xaml

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 4720ea0f6ed74638db8b01f3ed5e35b575fb748dbb92809436c4fe76a13fbded |
| 파일 분류 | code |
| 원본 크기/행 | 141,094 bytes / 1,778 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CRecipeView.xaml) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/e3dcdfda2fb72af628bc.svg)

## 화면 구성과 코드 비하인드 연결

| 항목 | 추출 값 |
| --- | --- |
| 코드 비하인드 후보 | Drilling.UI/Views/CRecipeView.xaml.cs |
| 이름 있는 요소 | ItemBorder, ToggleButton, Shell, PART_Popup, RecipeFilesPanel, RecipeEditorPanel, CellParameterPanel, CellShotMapViewport, CellShotMapZoomContent, CellShotMapScaleTransform, CellShotMapTranslateTransform, CellShotMapSurface, CellShotMapHoverTip, CellShotMapHoverTipTranslateTransform, CellShotMapHoverTipText, RecipePreviewViewport, RecipePreviewZoomContent, RecipePreviewScaleTransform, RecipePreviewTranslateTransform, RecipePreviewHoverTip, RecipePreviewHoverTipTranslateTransform, RecipePreviewHoverTipText, HistoryPanel, HistoryExpandButton, ChangeHistoryGrid |
| 이벤트 개수 | 33 |
| Binding 표현 개수 | 177 |

이름 있는 요소는 WPF가 필드를 생성할 수 있는 XAML 선언입니다. 문서 추출기는 WPF 생성 코드를 만들거나 로드하지 않으므로 C# 원문 멤버 수에 합산하지 않습니다.

| 요소 이름 | 원본 범위 |
| --- | --- |
| ItemBorder | L65–65 |
| ToggleButton | L87–87 |
| Shell | L88–88 |
| PART_Popup | L90–90 |
| RecipeFilesPanel | L222–222 |
| RecipeEditorPanel | L506–506 |
| CellParameterPanel | L654–654 |
| CellShotMapViewport | L1172–1172 |
| CellShotMapZoomContent | L1184–1184 |
| CellShotMapScaleTransform | L1188–1188 |
| CellShotMapTranslateTransform | L1191–1191 |
| CellShotMapSurface | L1195–1195 |
| CellShotMapHoverTip | L1209–1209 |
| CellShotMapHoverTipTranslateTransform | L1221–1221 |
| CellShotMapHoverTipText | L1223–1223 |
| RecipePreviewViewport | L1423–1423 |
| RecipePreviewZoomContent | L1438–1438 |
| RecipePreviewScaleTransform | L1442–1442 |
| RecipePreviewTranslateTransform | L1445–1445 |
| RecipePreviewHoverTip | L1495–1495 |
| RecipePreviewHoverTipTranslateTransform | L1507–1507 |
| RecipePreviewHoverTipText | L1509–1509 |
| HistoryPanel | L1725–1725 |
| HistoryExpandButton | L1739–1739 |
| ChangeHistoryGrid | L1744–1744 |

| 이벤트 | 핸들러 이름 | 원본 범위 | 해석 |
| --- | --- | --- | --- |
| IsVisibleChanged | RecipeView_IsVisibleChanged | L10–10 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManagedItemInput | L718–718 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManagedItemInput | L730–730 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManagedItemInput | L742–742 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManagedItemInput | L814–814 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManagedItemInput | L826–826 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManagedItemInput | L845–845 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManagedItemInput | L918–918 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ToggleCellPlacement_Click | L955–955 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenCellPlacementWizard_Click | L964–964 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenCellOverviewInput | L1044–1044 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenCellOverviewInput | L1045–1045 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenCellOverviewInput | L1046–1046 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | CellShotMap_PreviewMouseWheel | L1177–1177 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseRightButtonDown | CellShotMap_PreviewMouseRightButtonDown | L1178–1178 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | CellShotMapResize_Click | L1181–1181 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeftButtonDown | SelectShotGroupFromMap | L1200–1200 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseMove | CellShotMapSurface_MouseMove | L1201–1201 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | CellShotMapSurface_MouseLeave | L1202–1202 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenShotGroupOffsetInput | L1371–1371 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenShotGroupOffsetInput | L1380–1380 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| LostMouseCapture | RecipePreview_LostMouseCapture | L1427–1427 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseWheel | RecipePreview_PreviewMouseWheel | L1428–1428 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonDown | RecipePreview_PreviewMouseLeftButtonDown | L1429–1429 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseRightButtonDown | RecipePreview_PreviewMouseRightButtonDown | L1430–1430 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseMove | RecipePreview_PreviewMouseMove | L1431–1431 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| PreviewMouseLeftButtonUp | RecipePreview_PreviewMouseLeftButtonUp | L1432–1432 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | RecipePreviewResize_Click | L1435–1435 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseMove | CellPreviewLabel_MouseMove | L1463–1463 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| MouseLeave | CellPreviewLabel_MouseLeave | L1464–1464 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManagedItemInput | L1584–1584 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | OpenManagedItemInput | L1704–1704 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |
| Click | ToggleHistory_Click | L1740–1740 | 코드 비하인드/이벤트 라우팅에서 실제 연결 확인 필요 |

| Binding 표현 | 원본 범위 |
| --- | --- |
| {Binding DataContext.CurrentScreen.Recipe.IsViewRecipeSelected, RelativeSource={RelativeSource AncestorType=UserControl}} | L24–24 |
| {Binding DataContext.CurrentScreen.Recipe.IsViewRecipeSelected, RelativeSource={RelativeSource AncestorType=UserControl}} | L75–75 |
| {Binding IsDropDownOpen, Mode=TwoWay, RelativeSource={RelativeSource TemplatedParent}} | L87–87 |
| {Binding SelectionBoxItem, RelativeSource={RelativeSource AncestorType=ComboBox}} | L88–88 |
| {Binding ActualWidth, ElementName=ToggleButton} | L90–90 |
| {Binding CurrentScreen.IsRecipeLayout, Converter={StaticResource BooleanToVisibilityConverter}} | L202–202 |
| {Binding CurrentScreen.Recipe.IsZeroDefenceCategory} | L213–213 |
| {Binding CurrentScreen.Recipe.RecipeFiles} | L268–268 |
| {Binding DataContext.CurrentScreen.Recipe.ViewCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L272–272 |
| {Binding FileName} | L273–273 |
| {Binding IsView} | L279–279 |
| {Binding IsSelect} | L282–282 |
| {Binding No} | L293–293 |
| {Binding IsView} | L301–301 |
| {Binding IsSelect} | L304–304 |
| {Binding FileName} | L315–315 |
| {Binding IsView} | L322–322 |
| {Binding IsSelect} | L325–325 |
| {Binding CurrentScreen.Recipe.PreviousRecipePageCommand} | L355–355 |
| {Binding CurrentScreen.Recipe.RecipeFilesPageText} | L357–357 |
| {Binding CurrentScreen.Recipe.NextRecipePageCommand} | L370–370 |
| {Binding CurrentScreen.Recipe.SelectCommand} | L379–379 |
| {Binding CurrentScreen.Recipe.CreateCommand} | L405–405 |
| {Binding CurrentScreen.Recipe.ModifyCommand} | L430–430 |
| {Binding CurrentScreen.Recipe.SaveCommand} | L457–457 |
| {Binding CurrentScreen.Recipe.DeleteCommand} | L480–480 |
| {Binding CurrentScreen.Recipe.IsCellCategory} | L517–517 |
| {Binding CurrentScreen.Recipe.IsCellCategory} | L529–529 |
| {Binding CurrentScreen.Recipe.ItemTabs} | L549–549 |
| {Binding DisplayName} | L557–557 |
| {Binding DataContext.CurrentScreen.Recipe.SelectCategoryCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L558–558 |
| {Binding Category} | L559–559 |
| {Binding IsSelected} | L566–566 |
| {Binding CurrentScreen.Recipe.GroupTabs} | L581–581 |
| {Binding CurrentScreen.Recipe.IsCellCategory} | L587–587 |
| {Binding CurrentScreen.Recipe.IsHeadCategory} | L590–590 |
| {Binding CurrentScreen.Recipe.IsZeroDefenceCategory} | L593–593 |
| {Binding Group} | L606–606 |
| {Binding DataContext.CurrentScreen.Recipe.SelectGroupCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L607–607 |
| {Binding Group} | L608–608 |
| {Binding IsSelected} | L618–618 |
| {Binding DataContext.CurrentScreen.Recipe.IsHeadCategory, RelativeSource={RelativeSource AncestorType=UserControl}} | L623–623 |
| {Binding CurrentScreen.Recipe.IsCellCategory, Converter={StaticResource BooleanToVisibilityConverter}} | L640–640 |
| {Binding DataContext.CurrentScreen.Recipe.IsCellPlacementExpanded, RelativeSource={RelativeSource AncestorType=UserControl}} | L667–667 |
| {Binding CurrentScreen.Recipe.GlassSizeXItem.Value} | L718–718 |
| {Binding CurrentScreen.Recipe.GlassSizeXItem} | L718–718 |
| {Binding CurrentScreen.Recipe.GlassSizeYItem.Value} | L730–730 |
| {Binding CurrentScreen.Recipe.GlassSizeYItem} | L730–730 |
| {Binding CurrentScreen.Recipe.MaxCellNumberItem.Value} | L742–742 |
| {Binding CurrentScreen.Recipe.MaxCellNumberItem} | L742–742 |
| {Binding CurrentScreen.Recipe.AkMarginXText} | L762–762 |
| {Binding CurrentScreen.Recipe.AkMarginYText} | L776–776 |
| {Binding CurrentScreen.Recipe.CellModelTypeCountItem.ValueOptions} | L790–790 |
| {Binding CurrentScreen.Recipe.CellModelTypeCountItem.Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L791–791 |
| {Binding CurrentScreen.Recipe.EscEdgeToGlassEdgeItem.Value} | L814–814 |
| {Binding CurrentScreen.Recipe.EscEdgeToGlassEdgeItem} | L814–814 |
| {Binding CurrentScreen.Recipe.GlassCenterToScannerCenterItem.Value} | L826–826 |
| {Binding CurrentScreen.Recipe.GlassCenterToScannerCenterItem} | L826–826 |
| {Binding CurrentScreen.Recipe.PixelSizeItem.Value} | L845–845 |
| {Binding CurrentScreen.Recipe.PixelSizeItem} | L845–845 |
| {Binding CurrentScreen.Recipe.SplitBeamCountItem.ValueOptions} | L865–865 |
| {Binding CurrentScreen.Recipe.SplitBeamCountItem.Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L866–866 |
| {Binding CurrentScreen.Recipe.ShotGroupPatternSummary} | L877–877 |
| {Binding CurrentScreen.Recipe.DistortionKeyItems} | L888–888 |
| {Binding DisplayText} | L911–911 |
| {Binding YItem.Value} | L916–916 |
| {Binding YItem} | L917–917 |
| {Binding YLabel} | L920–920 |
| {Binding CurrentScreen.Recipe.CurrentCellIndicatorText} | L948–948 |
| {Binding DataContext.CurrentScreen.Recipe.CellPlacementExpandButtonText, RelativeSource={RelativeSource AncestorType=UserControl}} | L954–954 |
| {Binding CurrentScreen.Recipe.CellOverviewRows} | L982–982 |
| {Binding IsCurrent} | L1018–1018 |
| {Binding CellNo} | L1029–1029 |
| {Binding DataContext.CurrentScreen.Recipe.SelectCellCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1030–1030 |
| {Binding CellNo} | L1031–1031 |
| {Binding FirstX} | L1044–1044 |
| {Binding FirstY} | L1045–1045 |
| {Binding Rotation} | L1046–1046 |
| {Binding ModelOptions} | L1050–1050 |
| {Binding ModelType, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1051–1051 |
| {Binding CurrentScreen.Recipe.IsCellDetailVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L1071–1071 |
| {Binding CurrentScreen.Recipe.PreviousCellCommand} | L1085–1085 |
| {Binding CurrentScreen.Recipe.SelectedCellNavigationText} | L1100–1100 |
| {Binding CurrentScreen.Recipe.NextCellCommand} | L1108–1108 |
| {Binding CurrentScreen.Recipe.BackToCellPreviewCommand} | L1120–1120 |
| {Binding CurrentScreen.Recipe.SelectedCellShotGroupTitle} | L1127–1127 |
| {Binding CurrentScreen.Recipe.CellShotMapPanelHeight} | L1141–1141 |
| {Binding CurrentScreen.Recipe.CellShotMapGridRow} | L1153–1153 |
| {Binding CurrentScreen.Recipe.CellShotMapGridRowSpan} | L1154–1154 |
| {Binding CurrentScreen.Recipe.CellShotMapGridColumn} | L1155–1155 |
| {Binding CurrentScreen.Recipe.CellShotMapGridColumnSpan} | L1156–1156 |
| {Binding CurrentScreen.Recipe.CellShotMapSurfaceWidth} | L1196–1196 |
| {Binding CurrentScreen.Recipe.CellShotMapSurfaceHeight} | L1197–1197 |
| {Binding CurrentScreen.Recipe.CellShotMapImage} | L1203–1203 |
| {Binding CurrentScreen.Recipe.CellShotDetailGridRow} | L1243–1243 |
| {Binding CurrentScreen.Recipe.CellShotDetailGridRowSpan} | L1244–1244 |
| {Binding CurrentScreen.Recipe.CellShotDetailGridColumn} | L1245–1245 |
| {Binding CurrentScreen.Recipe.CellShotDetailGridColumnSpan} | L1246–1246 |
| {Binding CurrentScreen.Recipe.CellShotDetailVerticalGap} | L1249–1249 |
| {Binding CurrentScreen.Recipe.SelectedShotDetailGridRow} | L1258–1258 |
| {Binding CurrentScreen.Recipe.SelectedShotDetailGridColumn} | L1259–1259 |
| {Binding CurrentScreen.Recipe.SelectedShotDetailGridColumnSpan} | L1260–1260 |
| {Binding CurrentScreen.Recipe.SelectedShotDetailImage} | L1277–1277 |
| {Binding CurrentScreen.Recipe.ShotInformationGridRow} | L1298–1298 |
| {Binding CurrentScreen.Recipe.ShotInformationGridColumn} | L1299–1299 |
| {Binding CurrentScreen.Recipe.ShotInformationGridColumnSpan} | L1300–1300 |
| {Binding CurrentScreen.Recipe.SelectedShotGroupGridText} | L1329–1329 |
| {Binding CurrentScreen.Recipe.SelectedShotGroupCenterText} | L1331–1331 |
| {Binding CurrentScreen.Recipe.SelectedShotGroupStateText} | L1334–1334 |
| {Binding CurrentScreen.Recipe.SelectedShotGroup.IsChessSkipped} | L1339–1339 |
| {Binding CurrentScreen.Recipe.SelectedShotGroup.IsInsideGlass} | L1342–1342 |
| {Binding CurrentScreen.Recipe.SelectedShotGroup.IsMasked} | L1345–1345 |
| {Binding CurrentScreen.Recipe.SelectedShotGroup.MaskingStateText} | L1353–1353 |
| {Binding CurrentScreen.Recipe.SelectedShotGroup.IsMasked} | L1358–1358 |
| {Binding CurrentScreen.Recipe.SelectedShotGroup.OffsetX} | L1371–1371 |
| {Binding CurrentScreen.Recipe.SelectedShotGroup} | L1371–1371 |
| {Binding CurrentScreen.Recipe.SelectedShotGroup.OffsetY} | L1380–1380 |
| {Binding CurrentScreen.Recipe.SelectedShotGroup} | L1380–1380 |
| {Binding CurrentScreen.Recipe.IsCellPreviewVisible, Converter={StaticResource BooleanToVisibilityConverter}} | L1393–1393 |
| {Binding CurrentScreen.Recipe.CellPreviewSummaryText} | L1408–1408 |
| {Binding CurrentScreen.Recipe.CellPreviewImage} | L1448–1448 |
| {Binding CurrentScreen.Recipe.CellPreviewLabels} | L1452–1452 |
| {Binding Width} | L1457–1457 |
| {Binding Height} | L1458–1458 |
| {Binding DataContext.CurrentScreen.Recipe.SelectPreviewCellCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1465–1465 |
| {Binding CellNo} | L1466–1466 |
| {Binding CurrentScreen.Recipe.IsHeadCategory, Converter={StaticResource BooleanToVisibilityConverter}} | L1521–1521 |
| {Binding CurrentScreen.Recipe.GroupTabs} | L1533–1533 |
| {Binding Group} | L1542–1542 |
| {Binding DataContext.CurrentScreen.Recipe.SelectGroupCommand, RelativeSource={RelativeSource AncestorType=UserControl}} | L1543–1543 |
| {Binding Group} | L1544–1544 |
| {Binding IsSelected} | L1555–1555 |
| {Binding CurrentScreen.Recipe.ManagedItems} | L1571–1571 |
| {Binding Group} | L1578–1578 |
| {Binding Item} | L1579–1579 |
| {Binding Value} | L1584–1584 |
| {Binding} | L1584–1584 |
| {Binding UsesSelectionEditor} | L1586–1586 |
| {Binding ValueOptions} | L1588–1588 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1588–1588 |
| {Binding UsesSelectionEditor} | L1591–1591 |
| {Binding Unit} | L1597–1597 |
| {Binding CurrentScreen.Recipe.HeadPreviewSummaryText} | L1618–1618 |
| {Binding CurrentScreen.Recipe.HeadPreviewImage} | L1639–1639 |
| {Binding CurrentScreen.Recipe.HeadPreviewLabels} | L1643–1643 |
| {Binding Width} | L1647–1647 |
| {Binding Height} | L1648–1648 |
| {Binding BackgroundBrush} | L1650–1650 |
| {Binding BorderBrush} | L1651–1651 |
| {Binding DisplayText} | L1655–1655 |
| {Binding TextBrush} | L1656–1656 |
| {Binding CurrentScreen.Recipe.ZeroDefence} | L1672–1672 |
| {Binding DataContext.CurrentScreen.Recipe.IsZeroDefenceCategory, RelativeSource={RelativeSource AncestorType=views:CRecipeView}, Converter={StaticResource BooleanToVisibilityConverter}} | L1673–1673 |
| {Binding CurrentScreen.Recipe.ManagedItems} | L1676–1676 |
| {Binding CurrentScreen.Recipe.IsCellCategory} | L1685–1685 |
| {Binding CurrentScreen.Recipe.IsHeadCategory} | L1688–1688 |
| {Binding CurrentScreen.Recipe.IsZeroDefenceCategory} | L1691–1691 |
| {Binding Group} | L1698–1698 |
| {Binding Item} | L1699–1699 |
| {Binding Value} | L1704–1704 |
| {Binding} | L1704–1704 |
| {Binding UsesSelectionEditor} | L1706–1706 |
| {Binding ValueOptions} | L1708–1708 |
| {Binding Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged} | L1708–1708 |
| {Binding UsesSelectionEditor} | L1711–1711 |
| {Binding Unit} | L1717–1717 |
| {Binding Description} | L1718–1718 |
| {Binding CurrentScreen.Recipe.ChangeHistory} | L1746–1746 |
| {Binding Time} | L1754–1754 |
| {Binding Action} | L1755–1755 |
| {Binding Recipe} | L1756–1756 |
| {Binding Tab} | L1757–1757 |
| {Binding Group} | L1758–1758 |
| {Binding Item} | L1759–1759 |
| {Binding Before} | L1760–1760 |
| {Binding After} | L1761–1761 |
| {Binding AfterBrush} | L1764–1764 |

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CRecipeView.xaml.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
