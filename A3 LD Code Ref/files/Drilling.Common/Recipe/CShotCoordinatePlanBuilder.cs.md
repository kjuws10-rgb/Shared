# Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 06e7b2ec5d73c11f9b210f91a4c8f2398fbbfa8cc1a2afa43537f5ebe6649eb6 |
| 파일 분류 | code |
| 원본 크기/행 | 79,591 bytes / 1,528 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/da5e7e31ae928a214f87.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CShotCoordinatePlanBuilder | ClassDeclaration | 9–697 | CShotCoordinatePlanBuilder |
| HeadField | RecordStructDeclaration | 452–452 | HeadField |
| HeadCalibration | RecordDeclaration | 453–454 | HeadCalibration |
| ST_ALIGN_SHOT_OFFSET | RecordDeclaration | 699–699 | ST_ALIGN_SHOT_OFFSET |
| CAlignShotOffsetData | ClassDeclaration | 700–831 | CAlignShotOffsetData |
| ST_RECIPE_SHOT_MASKING_RESULT | RecordDeclaration | 833–852 | ST_RECIPE_SHOT_MASKING_RESULT |
| CRecipeShotMaskingPlan | ClassDeclaration | 854–1183 | CRecipeShotMaskingPlan |
| ST_MASKING_POINT | RecordStructDeclaration | 1089–1095 | ST_MASKING_POINT |
| ST_EDGE_CORNER_MASKING_AREA | RecordDeclaration | 1097–1103 | ST_EDGE_CORNER_MASKING_AREA |
| ST_MODEL_PATTERN_AREA | RecordDeclaration | 1105–1114 | ST_MODEL_PATTERN_AREA |
| ST_MODEL_MASKING_AREA | RecordDeclaration | 1115–1124 | ST_MODEL_MASKING_AREA |
| ST_MASKING_RECT | RecordStructDeclaration | 1126–1142 | ST_MASKING_RECT |
| ST_MASKING_HOLE_AREA | RecordDeclaration | 1144–1150 | ST_MASKING_HOLE_AREA |
| ST_EDGE_MASKING_AREA | RecordDeclaration | 1152–1182 | ST_EDGE_MASKING_AREA |
| CReviewOffsetData | ClassDeclaration | 1186–1315 | CReviewOffsetData |
| CReviewOffsetValidationException | ClassDeclaration | 1317–1327 | CReviewOffsetValidationException: IOException |
| ST_SCANNER_AXIS_TRANSFORM | RecordStructDeclaration | 1329–1350 | ST_SCANNER_AXIS_TRANSFORM |
| CScannerAxisTransform | ClassDeclaration | 1352–1448 | CScannerAxisTransform |
| ST_HEAD_SHOT_POINT | RecordDeclaration | 1450–1487 | ST_HEAD_SHOT_POINT |
| ST_SHOT_COORDINATE_PLAN | RecordDeclaration | 1489–1489 | ST_SHOT_COORDINATE_PLAN |
| ST_DESIGN_SHOT_POINT | RecordDeclaration | 1490–1509 | ST_DESIGN_SHOT_POINT |
| ST_PREPARED_SHOT_POINT | RecordDeclaration | 1511–1527 | ST_PREPARED_SHOT_POINT |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Build | MethodDeclaration | L11–12 | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| BuildManualMof | MethodDeclaration | L14–15 | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildManualMof(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IReadOnlySet<int>?) |
| BuildForDisplay | MethodDeclaration | L17–23 | (Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Plan, System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> DesignShots) Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildForDisplay(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| BuildCore | MethodDeclaration | L25–270 | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildCore(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IReadOnlySet<int>?, System.Action<System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>>?) |
| IsProcessingHead | LocalFunctionStatement | L46–46 | bool IsProcessingHead(int) |
| SelectItem | LocalFunctionStatement | L260–266 | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT SelectItem(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int) |
| ReadOffsetScale | MethodDeclaration | L272–279 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadOffsetScale(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| BuildDesignShots | MethodDeclaration | L283–289 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| BuildDesignShots | MethodDeclaration | L291–362 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| HasOffsets | LocalFunctionStatement | L300–300 | bool HasOffsets(string) |
| OrderShots | MethodDeclaration | L364–427 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.OrderShots(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, double) |
| SelectGroupKey | LocalFunctionStatement | L366–369 | double SelectGroupKey(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| SelectDescendingRowKey | LocalFunctionStatement | L372–375 | double SelectDescendingRowKey(System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| SelectAscendingRowKey | LocalFunctionStatement | L377–380 | double SelectAscendingRowKey(System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| SelectHeadNo | LocalFunctionStatement | L384–387 | int SelectHeadNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| SelectHeadGroupKey | LocalFunctionStatement | L389–392 | int SelectHeadGroupKey(System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| SelectScannerGx | LocalFunctionStatement | L394–397 | double SelectScannerGx(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| SelectScannerGy | LocalFunctionStatement | L399–402 | double SelectScannerGy(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| SelectCellNo | LocalFunctionStatement | L404–407 | int SelectCellNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| SelectCellShotNo | LocalFunctionStatement | L409–412 | int SelectCellShotNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| UseScannerGyForMachiningSort | MethodDeclaration | L429–450 | bool Drilling.Common.Recipe.CShotCoordinatePlanBuilder.UseScannerGyForMachiningSort(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| AssignHeadNo | MethodDeclaration | L456–472 | int Drilling.Common.Recipe.CShotCoordinatePlanBuilder.AssignHeadNo(double, Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField[], int[]) |
| BuildActiveHeadNumbers | MethodDeclaration | L474–491 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildActiveHeadNumbers(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| ReadHeadUse | MethodDeclaration | L493–496 | bool Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadUse(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| ReadHeadCenterX | MethodDeclaration | L498–505 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadCenterX(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double) |
| ReadHeadCenterY | MethodDeclaration | L507–518 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadCenterY(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| ReadHeadDefaultOffset | MethodDeclaration | L520–523 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadDefaultOffset(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, string) |
| ReadFirstBeamOffset | MethodDeclaration | L525–528 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadFirstBeamOffset(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, string) |
| ReadHeadEncoderScale | MethodDeclaration | L530–533 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadEncoderScale(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double) |
| ConvertRecipeYToStageY | MethodDeclaration | L535–538 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ConvertRecipeYToStageY(double) |
| ApplyScannerAxis | MethodDeclaration | L540–543 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ApplyScannerAxis(double, double, double) |
| ReadScannerReferenceOffsetX | MethodDeclaration | L545–550 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadScannerReferenceOffsetX(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ReadDirection | MethodDeclaration | L552–586 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| ShouldIncludeItem | LocalFunctionStatement | L554–557 | bool ShouldIncludeItem(string) |
| NormalizeDirection | MethodDeclaration | L588–596 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.NormalizeDirection(double, string) |
| ToShotKey | MethodDeclaration | L598–601 | string Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ToShotKey(int, int) |
| ReadDouble | MethodDeclaration | L603–619 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| ShouldIncludeItem | LocalFunctionStatement | L605–608 | bool ShouldIncludeItem(string) |
| ReadNullableDouble | MethodDeclaration | L621–637 | double? Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadNullableDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) |
| ShouldIncludeItem | LocalFunctionStatement | L623–626 | bool ShouldIncludeItem(string) |
| ReadInt | MethodDeclaration | L639–665 | int Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) |
| ShouldIncludeItem | LocalFunctionStatement | L641–644 | bool ShouldIncludeItem(string) |
| ReadBool | MethodDeclaration | L667–696 | bool Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, params string[]) |
| ShouldIncludeItem | LocalFunctionStatement | L669–672 | bool ShouldIncludeItem(string) |
| MaximumAbsoluteOffset | FieldDeclaration | L702–702 | double Drilling.Common.Recipe.CAlignShotOffsetData.MaximumAbsoluteOffset |
| ParameterPattern | FieldDeclaration | L703–703 | System.Text.RegularExpressions.Regex Drilling.Common.Recipe.CAlignShotOffsetData.ParameterPattern |
| IsParameterKey | MethodDeclaration | L704–704 | bool Drilling.Common.Recipe.CAlignShotOffsetData.IsParameterKey(string) |
| ParameterKey | MethodDeclaration | L705–705 | string Drilling.Common.Recipe.CAlignShotOffsetData.ParameterKey(int, string, string) |
| RoundValue | MethodDeclaration | L706–713 | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) |
| FormatValue | MethodDeclaration | L715–715 | string Drilling.Common.Recipe.CAlignShotOffsetData.FormatValue(double) |
| ReadValue | MethodDeclaration | L716–723 | double Drilling.Common.Recipe.CAlignShotOffsetData.ReadValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| Calculate | MethodDeclaration | L725–749 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET> Drilling.Common.Recipe.CAlignShotOffsetData.Calculate(Drilling.Common.Managers.ST_RECIPE_DEFINITION, Drilling.Common.Correction.CAlignInterpolation, Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS) |
| ZeroValues | MethodDeclaration | L751–758 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET> Drilling.Common.Recipe.CAlignShotOffsetData.ZeroValues(Drilling.Common.Managers.ST_RECIPE_DEFINITION, Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS) |
| BuildDesignParameters | MethodDeclaration | L760–771 | System.Collections.Generic.Dictionary<string, string> Drilling.Common.Recipe.CAlignShotOffsetData.BuildDesignParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION, Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS) |
| Apply | MethodDeclaration | L773–816 | Drilling.Common.Managers.ST_RECIPE_DEFINITION Drilling.Common.Recipe.CAlignShotOffsetData.Apply(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET>) |
| Add | LocalFunctionStatement | L786–815 | void Add(Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET, string, double) |
| RetainUneditedOffsets | MethodDeclaration | L820–830 | Drilling.Common.Managers.ST_RECIPE_DEFINITION Drilling.Common.Recipe.CAlignShotOffsetData.RetainUneditedOffsets(Drilling.Common.Managers.ST_RECIPE_DEFINITION, Drilling.Common.Managers.ST_RECIPE_DEFINITION?) |
| Empty | PropertyDeclaration | L835–835 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.Empty |
| get_Empty | GetAccessorDeclaration | L835–835 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.Empty.get |
| IsMasked | PropertyDeclaration | L837–843 | bool Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.IsMasked |
| get_IsMasked | GetAccessorDeclaration | L839–842 | bool Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.IsMasked.get |
| ShouldSkipLaser | PropertyDeclaration | L845–851 | bool Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.ShouldSkipLaser |
| get_ShouldSkipLaser | GetAccessorDeclaration | L847–850 | bool Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.ShouldSkipLaser.get |
| MaximumCellModelTypeCount | FieldDeclaration | L856–856 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.MaximumCellModelTypeCount |
| MaximumMaskingHoleCount | FieldDeclaration | L857–857 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.MaximumMaskingHoleCount |
| Epsilon | FieldDeclaration | L858–858 | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.Epsilon |
| _models | FieldDeclaration | L859–859 | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA> Drilling.Common.Recipe.CRecipeShotMaskingPlan._models |
| _modelPatterns | FieldDeclaration | L860–860 | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA> Drilling.Common.Recipe.CRecipeShotMaskingPlan._modelPatterns |
| _cellModelTypes | FieldDeclaration | L861–861 | System.Collections.Generic.IReadOnlyDictionary<int, int> Drilling.Common.Recipe.CRecipeShotMaskingPlan._cellModelTypes |
| _modelTypeCount | FieldDeclaration | L862–862 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan._modelTypeCount |
| _splitBeamCount | FieldDeclaration | L863–863 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan._splitBeamCount |
| .ctor | ConstructorDeclaration | L864–877 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.CRecipeShotMaskingPlan(System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA>, System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA>, System.Collections.Generic.IReadOnlyDictionary<int, int>, int, int) |
| Build | MethodDeclaration | L879–917 | Drilling.Common.Recipe.CRecipeShotMaskingPlan Drilling.Common.Recipe.CRecipeShotMaskingPlan.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| EvaluateShot | MethodDeclaration | L919–920 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.EvaluateShot(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| EvaluateDesignShot | MethodDeclaration | L922–923 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.EvaluateDesignShot(Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT) |
| Evaluate | MethodDeclaration | L925–982 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.Evaluate(int, int, int) |
| GetModelType | MethodDeclaration | L984–987 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.GetModelType(int) |
| IsChessSkipped | MethodDeclaration | L989–998 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.IsChessSkipped(int, int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA) |
| BuildModel | MethodDeclaration | L1000–1020 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA Drilling.Common.Recipe.CRecipeShotMaskingPlan.BuildModel(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| BuildEdge | MethodDeclaration | L1022–1046 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA? Drilling.Common.Recipe.CRecipeShotMaskingPlan.BuildEdge(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| ReadInt | MethodDeclaration | L1048–1069 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) |
| ReadDouble | MethodDeclaration | L1071–1082 | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| PositiveModulo | MethodDeclaration | L1084–1087 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.PositiveModulo(int, int) |
| FromPositiveOffset | MethodDeclaration | L1091–1094 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT.FromPositiveOffset(double, double) |
| Touches | MethodDeclaration | L1099–1102 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_CORNER_MASKING_AREA.Touches(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) |
| HasMasking | PropertyDeclaration | L1117–1123 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA.HasMasking |
| get_HasMasking | GetAccessorDeclaration | L1119–1122 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA.HasMasking.get |
| FromCenter | MethodDeclaration | L1128–1131 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.FromCenter(double, double, double) |
| FromCorners | MethodDeclaration | L1133–1136 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.FromCorners(double, double, double, double) |
| Intersects | MethodDeclaration | L1138–1141 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.Intersects(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) |
| Intersects | MethodDeclaration | L1146–1149 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_HOLE_AREA.Intersects(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) |
| Create | MethodDeclaration | L1154–1171 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_CORNER_MASKING_AREA? Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA.Create(int, int, double, double) |
| AddCorner | MethodDeclaration | L1173–1181 | void Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA.AddCorner(System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>, double, double, double, double) |
| IsParameterKey | MethodDeclaration | L1188–1205 | bool Drilling.Common.Recipe.CReviewOffsetData.IsParameterKey(string) |
| RemoveFromParameters | MethodDeclaration | L1207–1211 | void Drilling.Common.Recipe.CReviewOffsetData.RemoveFromParameters(System.Collections.Generic.IDictionary<string, string>) |
| ValidateRows | MethodDeclaration | L1213–1216 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Drilling.Common.Recipe.CReviewOffsetData.ValidateRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) |
| FreezeRows | MethodDeclaration | L1218–1225 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.Common.Recipe.CReviewOffsetData.FreezeRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) |
| Snapshot | MethodDeclaration | L1228–1230 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.Snapshot(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| WithOffsets | MethodDeclaration | L1232–1236 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.WithOffsets(System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| ValidateCore | MethodDeclaration | L1238–1266 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Drilling.Common.Recipe.CReviewOffsetData.ValidateCore(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken, out System.Collections.Generic.Dictionary<(int Cell, string Shot), int>) |
| ApplyToParameters | MethodDeclaration | L1268–1284 | void Drilling.Common.Recipe.CReviewOffsetData.ApplyToParameters(System.Collections.Generic.IDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| HasMeasurementValue | MethodDeclaration | L1288–1301 | bool Drilling.Common.Recipe.CReviewOffsetData.HasMeasurementValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| IsDesignCoordinate | MethodDeclaration | L1303–1311 | bool Drilling.Common.Recipe.CReviewOffsetData.IsDesignCoordinate(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| ToScanner | MethodDeclaration | L1313–1313 | (double X, double Y) Drilling.Common.Recipe.CReviewOffsetData.ToScanner(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double, bool) |
| ToDesign | MethodDeclaration | L1314–1314 | (double X, double Y) Drilling.Common.Recipe.CReviewOffsetData.ToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double, bool) |
| FilePath | PropertyDeclaration | L1319–1319 | string Drilling.Common.Recipe.CReviewOffsetValidationException.FilePath |
| get_FilePath | GetAccessorDeclaration | L1319–1319 | string Drilling.Common.Recipe.CReviewOffsetValidationException.FilePath.get |
| RowNumber | PropertyDeclaration | L1320–1320 | int Drilling.Common.Recipe.CReviewOffsetValidationException.RowNumber |
| get_RowNumber | GetAccessorDeclaration | L1320–1320 | int Drilling.Common.Recipe.CReviewOffsetValidationException.RowNumber.get |
| .ctor | ConstructorDeclaration | L1322–1326 | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) |
| Apply | MethodDeclaration | L1331–1349 | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) |
| ReadStageDirection | MethodDeclaration | L1354–1354 | double Drilling.Common.Recipe.CScannerAxisTransform.ReadStageDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| CreateDefault | MethodDeclaration | L1355–1358 | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.CreateDefault(int) |
| Read | MethodDeclaration | L1360–1365 | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| Read | MethodDeclaration | L1367–1372 | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| DesignOffsetToScanner | MethodDeclaration | L1374–1379 | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.DesignOffsetToScanner(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, double, double) |
| DesignOffsetToScanner | MethodDeclaration | L1381–1386 | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.DesignOffsetToScanner(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) |
| Format | MethodDeclaration | L1388–1391 | string Drilling.Common.Recipe.CScannerAxisTransform.Format(Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM) |
| ScannerOffsetToDesign | MethodDeclaration | L1393–1403 | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.ScannerOffsetToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) |
| ReadOnOff | MethodDeclaration | L1405–1408 | bool Drilling.Common.Recipe.CScannerAxisTransform.ReadOnOff(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, string) |
| ReadOnOff | MethodDeclaration | L1410–1421 | bool Drilling.Common.Recipe.CScannerAxisTransform.ReadOnOff(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, bool, string) |
| ParseOnOff | MethodDeclaration | L1423–1442 | bool Drilling.Common.Recipe.CScannerAxisTransform.ParseOnOff(string?, bool, string) |
| FormatOnOff | MethodDeclaration | L1444–1447 | string Drilling.Common.Recipe.CScannerAxisTransform.FormatOnOff(bool) |
| AlignOffsetX | PropertyDeclaration | L1483–1483 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetX |
| get_AlignOffsetX | GetAccessorDeclaration | L1483–1483 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetX.get |
| set_AlignOffsetX | InitAccessorDeclaration | L1483–1483 | void Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetX.init |
| AlignOffsetY | PropertyDeclaration | L1484–1484 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetY |
| get_AlignOffsetY | GetAccessorDeclaration | L1484–1484 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetY.get |
| set_AlignOffsetY | InitAccessorDeclaration | L1484–1484 | void Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetY.init |
| AlignScannerOffsetX | PropertyDeclaration | L1485–1485 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetX |
| get_AlignScannerOffsetX | GetAccessorDeclaration | L1485–1485 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetX.get |
| set_AlignScannerOffsetX | InitAccessorDeclaration | L1485–1485 | void Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetX.init |
| AlignScannerOffsetY | PropertyDeclaration | L1486–1486 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetY |
| get_AlignScannerOffsetY | GetAccessorDeclaration | L1486–1486 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetY.get |
| set_AlignScannerOffsetY | InitAccessorDeclaration | L1486–1486 | void Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetY.init |
| ReviewOffsetIsDesign | PropertyDeclaration | L1508–1508 | bool Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT.ReviewOffsetIsDesign |
| get_ReviewOffsetIsDesign | GetAccessorDeclaration | L1508–1508 | bool Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT.ReviewOffsetIsDesign.get |
| set_ReviewOffsetIsDesign | InitAccessorDeclaration | L1508–1508 | void Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT.ReviewOffsetIsDesign.init |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `Build` · L11–12

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11–12](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L11-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CAutoFineReviewCoordinator.cs:231–231](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L231-L231) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.Common/Review/CReviewManager.cs:526–526](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L526-L526) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L29-L29) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.Common/Station/CStationProcess.cs:1627–1627](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1627-L1627) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L302-L302) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:808–808](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L808-L808) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1070–1070](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1070-L1070) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1225–1225](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1225-L1225) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs:344–344](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L344-L344) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:859–859](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L859-L859) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6399–6399](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6399-L6399) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3429–3429](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3429-L3429) | CShotCoordinatePlanBuilder.Build | False |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:2850–2850](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L2850-L2850) | CShotCoordinatePlanBuilder.Build | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L23-L23) | CShotCoordinatePlanBuilder.Build | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L37-L37) | CShotCoordinatePlanBuilder.Build | False |
| [tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L164-L164) | CShotCoordinatePlanBuilder.Build | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/Program.cs#L109-L109) | CShotCoordinatePlanBuilder.Build | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | BuildCore | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildCore(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IReadOnlySet<int>?, System.Action<System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>>?) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:25 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCore(parameters, manualMof: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildManualMof` · L14–15

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:14–15](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L14-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildManualMof(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IReadOnlySet<int>?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| selectedHeads | System.Collections.Generic.IReadOnlySet<int>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStationProcess.cs:1626–1626](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1626-L1626) | CShotCoordinatePlanBuilder.BuildManualMof | False |
| [Drilling.UI/CRootView.cs:2043–2043](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L2043-L2043) | CShotCoordinatePlanBuilder.BuildManualMof | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | BuildCore | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildCore(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IReadOnlySet<int>?, System.Action<System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>>?) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:25 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCore(parameters, manualMof: true, selectedHeads) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildForDisplay` · L17–23

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:17–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L17-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Plan, System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> DesignShots) Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildForDisplay(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | (Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Plan, System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> DesignShots) |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:5919–5919](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L5919-L5919) | CShotCoordinatePlanBuilder.BuildForDisplay | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8162–8162](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8162-L8162) | CShotCoordinatePlanBuilder.BuildForDisplay | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | BuildCore | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildCore(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IReadOnlySet<int>?, System.Action<System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>>?) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:25 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<ST_DESIGN_SHOT_POINT> design = []; |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: design = [] |
| 21 | assignment | 값을 대상에 대입합니다: design = shots |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCore(parameters, false, captureDesign: shots => design = shots) |
| 21 | local-declaration | 지역 변수를 선언합니다: var plan = BuildCore(parameters, false, captureDesign: shots => design = shots); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: plan = BuildCore(parameters, false, captureDesign: shots => design = shots) |
| 22 | return | 호출자에게 값 또는 제어를 반환합니다: return (plan, design); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCore` · L25–270

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:25–270](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L25-L270)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildCore(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IReadOnlySet<int>?, System.Action<System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>>?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| manualMof | bool | None | False /  |
| selectedHeads | System.Collections.Generic.IReadOnlySet<int>? | None | True / null |
| captureDesign | System.Action<System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L12-L12) | BuildCore | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L15-L15) | BuildCore | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L21-L21) | BuildCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 28 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 30 | CAlignKeyMarginSettings.Read | resolved | Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS Drilling.Common.Managers.CAlignKeyMarginSettings.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Managers/CAlignKeyMarginSettings.cs:21 |
| 31 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 31 | ReadInt | resolved | int Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:639 |
| 32 | ReadInt | resolved | int Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:639 |
| 35 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 38 | BuildActiveHeadNumbers(parameters, headCount).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 38 | BuildActiveHeadNumbers | resolved | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildActiveHeadNumbers(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:474 |
| 42 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 43 | activeHeadSet.IsSupersetOf | resolved | bool System.Collections.Generic.HashSet<int>.IsSupersetOf(System.Collections.Generic.IEnumerable<int>) |
| 44 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 47 | Enumerable.Range(1, headCount).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 47 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 48 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 49 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 50 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 51 | ReadDirection | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:552 |
| 52 | Math.Abs | resolved | double System.Math.Abs(double) |
| 52 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 54 | ReadScannerReferenceOffsetX | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadScannerReferenceOffsetX(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:545 |
| 55 | CManualMofShiftOffset.ReadAxis | resolved | double Drilling.Common.Managers.CManualMofShiftOffset.ReadAxis(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Managers/CManualMofShiftOffset.cs:42 |
| 55 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 56 | CManualMofShiftOffset.ReadAxis | resolved | double Drilling.Common.Managers.CManualMofShiftOffset.ReadAxis(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Managers/CManualMofShiftOffset.cs:42 |
| 56 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 60 | CManualMofShiftOffset.ReadRange | resolved | double? Drilling.Common.Managers.CManualMofShiftOffset.ReadRange(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Managers/CManualMofShiftOffset.cs:17 |
| 61 | CManualMofShiftOffset.RangeError | resolved | string? Drilling.Common.Managers.CManualMofShiftOffset.RangeError(double, double, double?) · Drilling.Common/Managers/CManualMofShiftOffset.cs:52 |
| 62 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 63 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 63 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 64 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 66 | ReadOffsetScale | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadOffsetScale(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:272 |
| 67 | ReadOffsetScale | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadOffsetScale(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:272 |
| 68 | BuildDesignShots | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:291 |
| 69 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>>.Invoke(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>) |
| 71 | assignmentHeadNos.Select(head => { var center = ReadHeadCenterX(parameters, head, alignKeyMargins.X); var width = ReadNullableDouble(parameters, $"H{head:00}_SCAN_FIELD_WIDTH_X", $"H{head:00}_HEAD_FIELD_WIDTH_X") ?? 110.0; var half = (width > 0 ? width : 110.0) / 2; return new HeadField(head, center, center - half, center + half); }).ToArray | resolved | Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField[] System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField>.ToArray<Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField>() |
| 71 | assignmentHeadNos.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField>(System.Func<int, Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField>) |
| 73 | ReadHeadCenterX | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadCenterX(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:498 |
| 74 | ReadNullableDouble | resolved | double? Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadNullableDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:621 |
| 76 | new HeadField | resolved | Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField.HeadField(int, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:452 |
| 81 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 84 | new List<ST_PREPARED_SHOT_POINT> | resolved | System.Collections.Generic.List<Drilling.Common.Recipe.ST_PREPARED_SHOT_POINT>.List(int) |
| 92 | AssignHeadNo | resolved | int Drilling.Common.Recipe.CShotCoordinatePlanBuilder.AssignHeadNo(double, Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField[], int[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:456 |
| 98 | AssignHeadNo | resolved | int Drilling.Common.Recipe.CShotCoordinatePlanBuilder.AssignHeadNo(double, Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField[], int[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:456 |
| 99 | activeHeadSet.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 104 | IsProcessingHead | resolved | bool IsProcessingHead(int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:46 |
| 104 | IsProcessingHead | resolved | bool IsProcessingHead(int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:46 |
| 106 | (masking ??= CRecipeShotMaskingPlan.Build(parameters)).EvaluateDesignShot | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.EvaluateDesignShot(Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:922 |
| 106 | CRecipeShotMaskingPlan.Build | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan Drilling.Common.Recipe.CRecipeShotMaskingPlan.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:879 |
| 110 | glassIssues.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 113 | activeHeadSet.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 120 | selectedHeads.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<int>.Contains(int) |
| 124 | new HeadCalibration | resolved | Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadCalibration.HeadCalibration(double, Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM, double, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:453 |
| 125 | ReadHeadCenterY | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadCenterY(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:507 |
| 125 | CScannerAxisTransform.Read | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1360 |
| 126 | ReadHeadDefaultOffset | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadDefaultOffset(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:520 |
| 126 | ReadHeadDefaultOffset | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadDefaultOffset(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:520 |
| 127 | ReadFirstBeamOffset | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadFirstBeamOffset(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:525 |
| 127 | ReadFirstBeamOffset | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadFirstBeamOffset(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:525 |
| 128 | ReadHeadEncoderScale | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadEncoderScale(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:530 |
| 131 | ConvertRecipeYToStageY | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ConvertRecipeYToStageY(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:535 |
| 133 | preparedShots.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Recipe.ST_PREPARED_SHOT_POINT>.Add(Drilling.Common.Recipe.ST_PREPARED_SHOT_POINT) |
| 133 | new ST_PREPARED_SHOT_POINT | resolved | Drilling.Common.Recipe.ST_PREPARED_SHOT_POINT.ST_PREPARED_SHOT_POINT(int, Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT, int, double, Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM, double, double, double, double, double, double, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1511 |
| 155 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 155 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 180 | Math.Abs | resolved | double System.Math.Abs(double) |
| 184 | new List<ST_HEAD_SHOT_POINT> | resolved | System.Collections.Generic.List<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.List(int) |
| 190 | Math.Abs | resolved | double System.Math.Abs(double) |
| 195 | Math.Abs | resolved | double System.Math.Abs(double) |
| 200 | ApplyScannerAxis | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ApplyScannerAxis(double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:540 |
| 204 | preparedShot.ScannerTransform.Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 205 | preparedShot.ScannerTransform.Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 206 | preparedShot.ScannerTransform.Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 206 | ConvertRecipeYToStageY | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ConvertRecipeYToStageY(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:535 |
| 207 | preparedShot.ScannerTransform.Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 207 | ConvertRecipeYToStageY | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ConvertRecipeYToStageY(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:535 |
| 210 | preparedShot.ScannerTransform.Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 212 | preparedShot.ScannerTransform.Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 217 | preparedShot.ScannerTransform.Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 225 | Math.Abs | resolved | double System.Math.Abs(double) |
| 226 | calculatedShots.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.Add(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 226 | new ST_HEAD_SHOT_POINT | resolved | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.ST_HEAD_SHOT_POINT(int, string, int, int, int, int, int, int, int, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1450 |
| 268 | OrderShots(calculatedShots, stageScanDirectionY).Select(SelectItem).ToArray | resolved | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ToArray<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>() |
| 268 | OrderShots(calculatedShots, stageScanDirectionY).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.Select<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| 268 | OrderShots | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.OrderShots(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:364 |
| 269 | new ST_SHOT_COORDINATE_PLAN | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN.ST_SHOT_COORDINATE_PLAN(int, int, double, double, double, System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1489 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(parameters) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignKeyMarginSettings.Read(parameters) |
| 30 | local-declaration | 지역 변수를 선언합니다: var alignKeyMargins = CAlignKeyMarginSettings.Read(parameters); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: alignKeyMargins = CAlignKeyMarginSettings.Read(parameters) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(ReadInt(parameters, 8, "HEAD_COUNT"), 1, 8) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, 8, "HEAD_COUNT") |
| 31 | local-declaration | 지역 변수를 선언합니다: var headCount = Math.Clamp(ReadInt(parameters, 8, "HEAD_COUNT"), 1, 8); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: headCount = Math.Clamp(ReadInt(parameters, 8, "HEAD_COUNT"), 1, 8) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, 0, "MAX_CELL_NUMBER") |
| 32 | local-declaration | 지역 변수를 선언합니다: var cellCount = ReadInt(parameters, 0, "MAX_CELL_NUMBER"); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: cellCount = ReadInt(parameters, 0, "MAX_CELL_NUMBER") |
| 33 | if | 조건에 따라 분기합니다: if (cellCount < CCellPatternCalculator.MinCellCount) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"MAX_CELL_NUMBER must be greater than or equal to {CCellPatternCalculator.MinCellCount}. Current value: {cellCount}") |
| 35 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"MAX_CELL_NUMBER must be greater than or equal to {CCellPatternCalculator.MinCellCount}. Current value: {cellCount}"); |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActiveHeadNumbers(parameters, headCount).ToHashSet() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActiveHeadNumbers(parameters, headCount) |
| 38 | local-declaration | 지역 변수를 선언합니다: var activeHeadSet = BuildActiveHeadNumbers(parameters, headCount).ToHashSet(); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: activeHeadSet = BuildActiveHeadNumbers(parameters, headCount).ToHashSet() |
| 39 | if | 조건에 따라 분기합니다: if (selectedHeads is not null) |
| 41 | if | 조건에 따라 분기합니다: if (selectedHeads.Count == 0) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("MANUAL에서 가공할 Head를 선택해 주세요.") |
| 42 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("MANUAL에서 가공할 Head를 선택해 주세요."); |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeadSet.IsSupersetOf(selectedHeads) |
| 43 | if | 조건에 따라 분기합니다: if (!activeHeadSet.IsSupersetOf(selectedHeads)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("선택한 Head 중 사용할 수 없는 Head가 있습니다. MANUAL의 Head 선택을 확인해 주세요.") |
| 44 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("선택한 Head 중 사용할 수 없는 Head가 있습니다. MANUAL의 Head 선택을 확인해 주세요."); |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, headCount).ToArray() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, headCount) |
| 47 | local-declaration | 지역 변수를 선언합니다: var assignmentHeadNos = Enumerable.Range(1, headCount).ToArray(); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: assignmentHeadNos = Enumerable.Range(1, headCount).ToArray() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, "GLASS_SIZE_X") |
| 48 | local-declaration | 지역 변수를 선언합니다: var glassSizeX = ReadDouble(parameters, 0.0, "GLASS_SIZE_X"); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: glassSizeX = ReadDouble(parameters, 0.0, "GLASS_SIZE_X") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, "GLASS_SIZE_Y") |
| 49 | local-declaration | 지역 변수를 선언합니다: var glassSizeY = ReadDouble(parameters, 0.0, "GLASS_SIZE_Y"); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: glassSizeY = ReadDouble(parameters, 0.0, "GLASS_SIZE_Y") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 16000.0, "SCAN_ENCODER_SCALE") |
| 50 | local-declaration | 지역 변수를 선언합니다: var encoderScale = ReadDouble(parameters, 16000.0, "SCAN_ENCODER_SCALE"); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: encoderScale = ReadDouble(parameters, 16000.0, "SCAN_ENCODER_SCALE") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDirection(parameters, -1.0, "STAGE_SCAN_DIRECTION_Y") |
| 51 | local-declaration | 지역 변수를 선언합니다: var stageScanDirectionY = ReadDirection(parameters, -1.0, "STAGE_SCAN_DIRECTION_Y"); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: stageScanDirectionY = ReadDirection(parameters, -1.0, "STAGE_SCAN_DIRECTION_Y") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ReadDouble(parameters, 0.0, "SCAN_START_DELAY_LENGTH_Y")) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, "SCAN_START_DELAY_LENGTH_Y") |
| 52 | local-declaration | 지역 변수를 선언합니다: var scanStartDelayLengthY = Math.Abs(ReadDouble(parameters, 0.0, "SCAN_START_DELAY_LENGTH_Y")); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: scanStartDelayLengthY = Math.Abs(ReadDouble(parameters, 0.0, "SCAN_START_DELAY_LENGTH_Y")) |
| 53 | local-declaration | 지역 변수를 선언합니다: var akMarginY = alignKeyMargins.Y; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: akMarginY = alignKeyMargins.Y |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScannerReferenceOffsetX(parameters) |
| 54 | local-declaration | 지역 변수를 선언합니다: var scannerReferenceOffsetX = ReadScannerReferenceOffsetX(parameters); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: scannerReferenceOffsetX = ReadScannerReferenceOffsetX(parameters) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualMofShiftOffset.ReadAxis(parameters, "SHIFT_OFFSET_X") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, "SHIFT_OFFSET_X") |
| 55 | conditional-expression | 조건에 따라 결과식을 선택합니다: manualMof ? CManualMofShiftOffset.ReadAxis(parameters, "SHIFT_OFFSET_X") : ReadDouble(parameters, 0.0, "SHIFT_OFFSET_X") |
| 55 | local-declaration | 지역 변수를 선언합니다: var shiftOffsetX = manualMof ? CManualMofShiftOffset.ReadAxis(parameters, "SHIFT_OFFSET_X") : ReadDouble(parameters, 0.0, "SHIFT_OFFSET_X"); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: shiftOffsetX = manualMof ? CManualMofShiftOffset.ReadAxis(parameters, "SHIFT_OFFSET_X") : ReadDouble(parameters, 0.0, "SHIFT_OFFSET_X") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualMofShiftOffset.ReadAxis(parameters, "SHIFT_OFFSET_Y") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, "SHIFT_OFFSET_Y") |
| 56 | conditional-expression | 조건에 따라 결과식을 선택합니다: manualMof ? CManualMofShiftOffset.ReadAxis(parameters, "SHIFT_OFFSET_Y") : ReadDouble(parameters, 0.0, "SHIFT_OFFSET_Y") |
| 56 | local-declaration | 지역 변수를 선언합니다: var shiftOffsetY = manualMof ? CManualMofShiftOffset.ReadAxis(parameters, "SHIFT_OFFSET_Y") : ReadDouble(parameters, 0.0, "SHIFT_OFFSET_Y"); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: shiftOffsetY = manualMof ? CManualMofShiftOffset.ReadAxis(parameters, "SHIFT_OFFSET_Y") : ReadDouble(parameters, 0.0, "SHIFT_OFFSET_Y") |
| 57 | if | 조건에 따라 분기합니다: if (manualMof) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualMofShiftOffset.ReadRange(parameters) |
| 60 | local-declaration | 지역 변수를 선언합니다: var range = CManualMofShiftOffset.ReadRange(parameters); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: range = CManualMofShiftOffset.ReadRange(parameters) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualMofShiftOffset.RangeError(shiftOffsetX, shiftOffsetY, range) |
| 61 | if | 조건에 따라 분기합니다: if (CManualMofShiftOffset.RangeError(shiftOffsetX, shiftOffsetY, range) is { } error) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(error) |
| 62 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(error); |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(glassSizeX) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(glassSizeY) |
| 63 | if | 조건에 따라 분기합니다: if (!double.IsFinite(glassSizeX) &#124;&#124; !double.IsFinite(glassSizeY) &#124;&#124; glassSizeX <= 0 &#124;&#124; glassSizeY <= 0) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Shift Offset과 Glass 크기를 확인해 주세요.") |
| 64 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Shift Offset과 Glass 크기를 확인해 주세요."); |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOffsetScale(parameters, "REVIEW_OFFSET_SCALE") |
| 66 | local-declaration | 지역 변수를 선언합니다: var reviewOffsetScale = ReadOffsetScale(parameters, "REVIEW_OFFSET_SCALE"); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: reviewOffsetScale = ReadOffsetScale(parameters, "REVIEW_OFFSET_SCALE") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOffsetScale(parameters, "ALIGN_OFFSET_SCALE") |
| 67 | local-declaration | 지역 변수를 선언합니다: var alignOffsetScale = ReadOffsetScale(parameters, "ALIGN_OFFSET_SCALE"); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: alignOffsetScale = ReadOffsetScale(parameters, "ALIGN_OFFSET_SCALE") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildDesignShots(parameters, cellCount) |
| 68 | local-declaration | 지역 변수를 선언합니다: var designShots = BuildDesignShots(parameters, cellCount); |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: designShots = BuildDesignShots(parameters, cellCount) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(designShots) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: assignmentHeadNos.Select(head => { var center = ReadHeadCenterX(parameters, head, alignKeyMargins.X); var width = ReadNullableDouble(parameters, $"H{head:00}_SCAN_FIELD_WIDTH_X", $"H{head:00}_HEAD_FIELD_WIDTH_X") ?? 110.… |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: assignmentHeadNos.Select(head => { var center = ReadHeadCenterX(parameters, head, alignKeyMargins.X); var width = ReadNullableDouble(parameters, $"H{head:00}_SCAN_FIELD_WIDTH_X", $"H{head:00}_HEAD_FIELD_WIDTH_X") ?? 110.… |
| 71 | local-declaration | 지역 변수를 선언합니다: var fields = assignmentHeadNos.Select(head => { var center = ReadHeadCenterX(parameters, head, alignKeyMargins.X); var width = ReadNullableDouble(parameters, $"H{head:00}_SCAN_FIELD_WIDTH_X", $"H{head:00}_HEAD_FIELD_WIDTH_X") ?? 1 |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: fields = assignmentHeadNos.Select(head => { var center = ReadHeadCenterX(parameters, head, alignKeyMargins.X); var width = ReadNullableDouble(parameters, $"H{head:00}_SCAN_FIELD_WIDTH_X", $"H{head:00}_HEAD_FIELD_WIDTH_X") ?? 110.0 |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadCenterX(parameters, head, alignKeyMargins.X) |
| 73 | local-declaration | 지역 변수를 선언합니다: var center = ReadHeadCenterX(parameters, head, alignKeyMargins.X); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: center = ReadHeadCenterX(parameters, head, alignKeyMargins.X) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadNullableDouble(parameters, $"H{head:00}_SCAN_FIELD_WIDTH_X", $"H{head:00}_HEAD_FIELD_WIDTH_X") |
| 74 | local-declaration | 지역 변수를 선언합니다: var width = ReadNullableDouble(parameters, $"H{head:00}_SCAN_FIELD_WIDTH_X", $"H{head:00}_HEAD_FIELD_WIDTH_X") ?? 110.0; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: width = ReadNullableDouble(parameters, $"H{head:00}_SCAN_FIELD_WIDTH_X", $"H{head:00}_HEAD_FIELD_WIDTH_X") ?? 110.0 |
| 75 | conditional-expression | 조건에 따라 결과식을 선택합니다: width > 0 ? width : 110.0 |
| 75 | local-declaration | 지역 변수를 선언합니다: var half = (width > 0 ? width : 110.0) / 2; |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: half = (width > 0 ? width : 110.0) / 2 |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HeadField(head, center, center - half, center + half) |
| 76 | return | 호출자에게 값 또는 제어를 반환합니다: return new HeadField(head, center, center - half, center + half); |
| 78 | local-declaration | 지역 변수를 선언합니다: var calibration = new HeadCalibration?[headCount + 1]; |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: calibration = new HeadCalibration?[headCount + 1] |
| 79 | local-declaration | 지역 변수를 선언합니다: var assignedHeadCounts = new int[headCount + 1]; |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: assignedHeadCounts = new int[headCount + 1] |
| 80 | conditional-expression | 조건에 따라 결과식을 선택합니다: manualMof && shiftOffsetX != 0 ? new int[headCount + 1] : null |
| 80 | local-declaration | 지역 변수를 선언합니다: var originalCounts = manualMof && shiftOffsetX != 0 ? new int[headCount + 1] : null; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: originalCounts = manualMof && shiftOffsetX != 0 ? new int[headCount + 1] : null |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 81 | local-declaration | 지역 변수를 선언합니다: var glassIssues = new List<string>(); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: glassIssues = new List<string>() |
| 82 | local-declaration | 지역 변수를 선언합니다: var outsideCount = 0; |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: outsideCount = 0 |
| 83 | local-declaration | 지역 변수를 선언합니다: CRecipeShotMaskingPlan? masking = null; |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: masking = null |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_PREPARED_SHOT_POINT>(designShots.Count) |
| 84 | local-declaration | 지역 변수를 선언합니다: var preparedShots = new List<ST_PREPARED_SHOT_POINT>(designShots.Count); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: preparedShots = new List<ST_PREPARED_SHOT_POINT>(designShots.Count) |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 85 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < designShots.Count; index++) |
| 87 | local-declaration | 지역 변수를 선언합니다: var designShot = designShots[index]; |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: designShot = designShots[index] |
| 88 | local-declaration | 지역 변수를 선언합니다: var scannerReferenceX = designShot.DesignX + scannerReferenceOffsetX; |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: scannerReferenceX = designShot.DesignX + scannerReferenceOffsetX |
| 90 | conditional-expression | 조건에 따라 결과식을 선택합니다: manualMof ? shiftOffsetX : 0 |
| 90 | local-declaration | 지역 변수를 선언합니다: var glassX = designShot.DesignX + (manualMof ? shiftOffsetX : 0); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: glassX = designShot.DesignX + (manualMof ? shiftOffsetX : 0) |
| 91 | local-declaration | 지역 변수를 선언합니다: var assignmentX = glassX + scannerReferenceOffsetX; |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: assignmentX = glassX + scannerReferenceOffsetX |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssignHeadNo(assignmentX, fields, assignedHeadCounts) |
| 92 | local-declaration | 지역 변수를 선언합니다: var headNo = AssignHeadNo(assignmentX, fields, assignedHeadCounts); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: headNo = AssignHeadNo(assignmentX, fields, assignedHeadCounts) |
| 93 | if | 조건에 따라 분기합니다: if (manualMof) |
| 95 | local-declaration | 지역 변수를 선언합니다: var originalHead = headNo; |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: originalHead = headNo |
| 96 | if | 조건에 따라 분기합니다: if (originalCounts is not null) |
| 98 | assignment | 값을 대상에 대입합니다: originalHead = AssignHeadNo(scannerReferenceX, fields, originalCounts) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssignHeadNo(scannerReferenceX, fields, originalCounts) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeadSet.Contains(originalHead) |
| 99 | if | 조건에 따라 분기합니다: if (activeHeadSet.Contains(originalHead)) |
| 102 | local-declaration | 지역 변수를 선언합니다: var glassY = designShot.DesignY - shiftOffsetY; |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: glassY = designShot.DesignY - shiftOffsetY |
| 103 | local-declaration | 지역 변수를 선언합니다: const double tolerance = 0.000001; |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: tolerance = 0.000001 |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsProcessingHead(originalHead) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsProcessingHead(headNo) |
| 104 | if | 조건에 따라 분기합니다: if ((IsProcessingHead(originalHead) &#124;&#124; IsProcessingHead(headNo)) && (glassX < -tolerance &#124;&#124; glassX > glassSizeX + tolerance &#124;&#124; glassY < -tolerance &#124;&#124; glassY > glassSizeY + tolerance) && !(masking ??= CRecipeShotMaskingPlan.B…) |
| 106 | assignment | 값을 대상에 대입합니다: masking ??= CRecipeShotMaskingPlan.Build(parameters) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (masking ??= CRecipeShotMaskingPlan.Build(parameters)).EvaluateDesignShot(designShot) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeShotMaskingPlan.Build(parameters) |
| 109 | if | 조건에 따라 분기합니다: if (glassIssues.Count < 8) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: glassIssues.Add($"{designShot.ShotKey} · X {glassX:0.######} / Y {glassY:0.######} mm") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeadSet.Contains(headNo) |
| 113 | if | 조건에 따라 분기합니다: if (headNo <= 0 &#124;&#124; !activeHeadSet.Contains(headNo)) |
| 115 | continue | 다음 반복으로 진행합니다: continue; |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedHeads.Contains(headNo) |
| 120 | if | 조건에 따라 분기합니다: if (selectedHeads is not null && !selectedHeads.Contains(headNo)) |
| 121 | continue | 다음 반복으로 진행합니다: continue; |
| 122 | local-declaration | 지역 변수를 선언합니다: var headCenterX = fields[headNo - 1].Center; |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: headCenterX = fields[headNo - 1].Center |
| 123 | assignment | 값을 대상에 대입합니다: var (headCenterY, scannerTransform, headDefaultOffsetX, headDefaultOffsetY, firstBeamOffsetX, firstBeamOffsetY, headEncoderScale) = calibration[headNo] ??= new HeadCalibration( ReadHeadCenterY(parameters, headNo), CScannerAxisTran |
| 124 | assignment | 값을 대상에 대입합니다: calibration[headNo] ??= new HeadCalibration( ReadHeadCenterY(parameters, headNo), CScannerAxisTransform.Read(parameters, headNo), ReadHeadDefaultOffset(parameters, headNo, "X"), ReadHeadDefaultOffset(parameters, headNo, "Y"), Read |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HeadCalibration( ReadHeadCenterY(parameters, headNo), CScannerAxisTransform.Read(parameters, headNo), ReadHeadDefaultOffset(parameters, headNo, "X"), ReadHeadDefaultOffset(parameters, headNo, "Y"), ReadFirstBeamOffse… |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadCenterY(parameters, headNo) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(parameters, headNo) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadDefaultOffset(parameters, headNo, "X") |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadDefaultOffset(parameters, headNo, "Y") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadFirstBeamOffset(parameters, headNo, "X") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadFirstBeamOffset(parameters, headNo, "Y") |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadEncoderScale(parameters, headNo, encoderScale) |
| 129 | local-declaration | 지역 변수를 선언합니다: var stageShotX = scannerReferenceX; |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: stageShotX = scannerReferenceX |
| 130 | local-declaration | 지역 변수를 선언합니다: var designDistanceYFromAlignKey = designShot.DesignY - akMarginY; |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: designDistanceYFromAlignKey = designShot.DesignY - akMarginY |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConvertRecipeYToStageY(designDistanceYFromAlignKey) |
| 131 | local-declaration | 지역 변수를 선언합니다: var stageShotY = ConvertRecipeYToStageY(designDistanceYFromAlignKey); |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: stageShotY = ConvertRecipeYToStageY(designDistanceYFromAlignKey) |
| 132 | local-declaration | 지역 변수를 선언합니다: var shotStageY = headCenterY + stageShotY; |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: shotStageY = headCenterY + stageShotY |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preparedShots.Add(new ST_PREPARED_SHOT_POINT( index, designShot, headNo, headCenterX, scannerTransform, headDefaultOffsetX, headDefaultOffsetY, firstBeamOffsetX, firstBeamOffsetY, stageShotX, shotStageY, designDistanceYF… |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_PREPARED_SHOT_POINT( index, designShot, headNo, headCenterX, scannerTransform, headDefaultOffsetX, headDefaultOffsetY, firstBeamOffsetX, firstBeamOffsetY, stageShotX, shotStageY, designDistanceYFromAlignKey, shotS… |
| 152 | if | 조건에 따라 분기합니다: if (outsideCount > 0) |
| 154 | conditional-expression | 조건에 따라 결과식을 선택합니다: outsideCount > glassIssues.Count ? $"\n... 외 {outsideCount - glassIssues.Count:N0}건" : "" |
| 154 | local-declaration | 지역 변수를 선언합니다: var more = outsideCount > glassIssues.Count ? $"\n... 외 {outsideCount - glassIssues.Count:N0}건" : ""; |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: more = outsideCount > glassIssues.Count ? $"\n... 외 {outsideCount - glassIssues.Count:N0}건" : "" |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Shift Offset 적용 불가\n조사 대상 SHOT {outsideCount:N0}개가 Glass 영역을 벗어납니다.\n\n{string.Join("\n", glassIssues)}{more}") |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", glassIssues) |
| 155 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Shift Offset 적용 불가\n조사 대상 SHOT {outsideCount:N0}개가 Glass 영역을 벗어납니다.\n\n{string.Join("\n", glassIssues)}{more}"); |
| 157 | local-declaration | 지역 변수를 선언합니다: var firstShotStageY = 0.0; |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: firstShotStageY = 0.0 |
| 158 | local-declaration | 지역 변수를 선언합니다: var firstShotDesignDistanceY = 0.0; |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: firstShotDesignDistanceY = 0.0 |
| 159 | if | 조건에 따라 분기합니다: if (preparedShots.Count > 0) |
| 161 | local-declaration | 지역 변수를 선언합니다: var firstShot = preparedShots[0]; |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: firstShot = preparedShots[0] |
| 162 | assignment | 값을 대상에 대입합니다: firstShotStageY = firstShot.ShotStageY |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: index = 1 |
| 163 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 1; index < preparedShots.Count; index++) |
| 165 | local-declaration | 지역 변수를 선언합니다: var preparedShot = preparedShots[index]; |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: preparedShot = preparedShots[index] |
| 166 | local-declaration | 지역 변수를 선언합니다: var shotStageY = preparedShot.ShotStageY; |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: shotStageY = preparedShot.ShotStageY |
| 167 | if | 조건에 따라 분기합니다: if (stageScanDirectionY < 0.0 && shotStageY > firstShotStageY) |
| 169 | assignment | 값을 대상에 대입합니다: firstShot = preparedShot |
| 170 | assignment | 값을 대상에 대입합니다: firstShotStageY = shotStageY |
| 172 | else | 앞 조건이 거짓인 경로입니다: else |
| 172 | if | 조건에 따라 분기합니다: if (stageScanDirectionY >= 0.0 && shotStageY < firstShotStageY) |
| 174 | assignment | 값을 대상에 대입합니다: firstShot = preparedShot |
| 175 | assignment | 값을 대상에 대입합니다: firstShotStageY = shotStageY |
| 179 | assignment | 값을 대상에 대입합니다: firstShotStageY = firstShot.ShotStageY |
| 180 | assignment | 값을 대상에 대입합니다: firstShotDesignDistanceY = Math.Abs(firstShot.DesignDistanceYFromAlignKey) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(firstShot.DesignDistanceYFromAlignKey) |
| 183 | local-declaration | 지역 변수를 선언합니다: var scanStartStageY = firstShotStageY - (stageScanDirectionY * scanStartDelayLengthY); |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: scanStartStageY = firstShotStageY - (stageScanDirectionY * scanStartDelayLengthY) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_HEAD_SHOT_POINT>(preparedShots.Count) |
| 184 | local-declaration | 지역 변수를 선언합니다: var calculatedShots = new List<ST_HEAD_SHOT_POINT>(preparedShots.Count); |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: calculatedShots = new List<ST_HEAD_SHOT_POINT>(preparedShots.Count) |
| 185 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 185 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < preparedShots.Count; index++) |
| 187 | local-declaration | 지역 변수를 선언합니다: var preparedShot = preparedShots[index]; |
| 187 | variable-initializer | 변수의 초기값을 지정합니다: preparedShot = preparedShots[index] |
| 188 | local-declaration | 지역 변수를 선언합니다: var baseStageWaitDistanceY = ((preparedShot.ShotStageY - scanStartStageY) * stageScanDirectionY) + firstShotDesignDistanceY; |
| 188 | variable-initializer | 변수의 초기값을 지정합니다: baseStageWaitDistanceY = ((preparedShot.ShotStageY - scanStartStageY) * stageScanDirectionY) + firstShotDesignDistanceY |
| 189 | local-declaration | 지역 변수를 선언합니다: var stageWaitDistanceY = baseStageWaitDistanceY - shiftOffsetY; |
| 189 | variable-initializer | 변수의 초기값을 지정합니다: stageWaitDistanceY = baseStageWaitDistanceY - shiftOffsetY |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(stageWaitDistanceY) |
| 190 | if | 조건에 따라 분기합니다: if (stageWaitDistanceY < 0.0 && Math.Abs(stageWaitDistanceY) <= 0.000001) |
| 192 | assignment | 값을 대상에 대입합니다: stageWaitDistanceY = 0.0 |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(baseStageWaitDistanceY) |
| 195 | if | 조건에 따라 분기합니다: if (baseStageWaitDistanceY < 0.0 && Math.Abs(baseStageWaitDistanceY) <= 0.000001) |
| 197 | assignment | 값을 대상에 대입합니다: baseStageWaitDistanceY = 0.0 |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyScannerAxis(preparedShot.StageShotX, preparedShot.HeadCenterX, 0.0) |
| 200 | local-declaration | 지역 변수를 선언합니다: var baseScannerX = ApplyScannerAxis(preparedShot.StageShotX, preparedShot.HeadCenterX, 0.0); |
| 200 | variable-initializer | 변수의 초기값을 지정합니다: baseScannerX = ApplyScannerAxis(preparedShot.StageShotX, preparedShot.HeadCenterX, 0.0) |
| 202 | local-declaration | 지역 변수를 선언합니다: var baseScannerY = -(stageWaitDistanceY * stageScanDirectionY); |
| 202 | variable-initializer | 변수의 초기값을 지정합니다: baseScannerY = -(stageWaitDistanceY * stageScanDirectionY) |
| 203 | local-declaration | 지역 변수를 선언합니다: var noShiftBaseScannerY = -(baseStageWaitDistanceY * stageScanDirectionY); |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: noShiftBaseScannerY = -(baseStageWaitDistanceY * stageScanDirectionY) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preparedShot.ScannerTransform.Apply(baseScannerX, baseScannerY) |
| 204 | local-declaration | 지역 변수를 선언합니다: var scannerBase = preparedShot.ScannerTransform.Apply(baseScannerX, baseScannerY); |
| 204 | variable-initializer | 변수의 초기값을 지정합니다: scannerBase = preparedShot.ScannerTransform.Apply(baseScannerX, baseScannerY) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preparedShot.ScannerTransform.Apply(baseScannerX, noShiftBaseScannerY) |
| 205 | local-declaration | 지역 변수를 선언합니다: var noShiftScannerBase = preparedShot.ScannerTransform.Apply(baseScannerX, noShiftBaseScannerY); |
| 205 | variable-initializer | 변수의 초기값을 지정합니다: noShiftScannerBase = preparedShot.ScannerTransform.Apply(baseScannerX, noShiftBaseScannerY) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preparedShot.ScannerTransform.Apply(preparedShot.HeadDefaultOffsetX, ConvertRecipeYToStageY(preparedShot.HeadDefaultOffsetY)) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConvertRecipeYToStageY(preparedShot.HeadDefaultOffsetY) |
| 206 | local-declaration | 지역 변수를 선언합니다: var headDefaultScannerOffset = preparedShot.ScannerTransform.Apply(preparedShot.HeadDefaultOffsetX, ConvertRecipeYToStageY(preparedShot.HeadDefaultOffsetY)); |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: headDefaultScannerOffset = preparedShot.ScannerTransform.Apply(preparedShot.HeadDefaultOffsetX, ConvertRecipeYToStageY(preparedShot.HeadDefaultOffsetY)) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preparedShot.ScannerTransform.Apply(preparedShot.FirstBeamOffsetX, ConvertRecipeYToStageY(preparedShot.FirstBeamOffsetY)) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConvertRecipeYToStageY(preparedShot.FirstBeamOffsetY) |
| 207 | local-declaration | 지역 변수를 선언합니다: var firstBeamScannerOffset = preparedShot.ScannerTransform.Apply(preparedShot.FirstBeamOffsetX, ConvertRecipeYToStageY(preparedShot.FirstBeamOffsetY)); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: firstBeamScannerOffset = preparedShot.ScannerTransform.Apply(preparedShot.FirstBeamOffsetX, ConvertRecipeYToStageY(preparedShot.FirstBeamOffsetY)) |
| 209 | local-declaration | 지역 변수를 선언합니다: var design = preparedShot.DesignShot; |
| 209 | variable-initializer | 변수의 초기값을 지정합니다: design = preparedShot.DesignShot |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preparedShot.ScannerTransform.Apply(design.AlignOffsetX, design.AlignOffsetY * stageScanDirectionY) |
| 210 | local-declaration | 지역 변수를 선언합니다: var alignScannerOffset = preparedShot.ScannerTransform.Apply(design.AlignOffsetX, design.AlignOffsetY * stageScanDirectionY); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: alignScannerOffset = preparedShot.ScannerTransform.Apply(design.AlignOffsetX, design.AlignOffsetY * stageScanDirectionY) |
| 211 | conditional-expression | 조건에 따라 결과식을 선택합니다: design.ReviewOffsetIsDesign ? preparedShot.ScannerTransform.Apply(design.ReviewOffsetX, design.ReviewOffsetY * stageScanDirectionY) : (design.ReviewOffsetX, design.ReviewOffsetY) |
| 211 | local-declaration | 지역 변수를 선언합니다: (double X, double Y) reviewScannerOffset = design.ReviewOffsetIsDesign ? preparedShot.ScannerTransform.Apply(design.ReviewOffsetX, design.ReviewOffsetY * stageScanDirectionY) : (design.ReviewOffsetX, design.ReviewOffsetY); |
| 211 | variable-initializer | 변수의 초기값을 지정합니다: reviewScannerOffset = design.ReviewOffsetIsDesign ? preparedShot.ScannerTransform.Apply(design.ReviewOffsetX, design.ReviewOffsetY * stageScanDirectionY) : (design.ReviewOffsetX, design.ReviewOffsetY) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preparedShot.ScannerTransform.Apply(design.ReviewOffsetX, design.ReviewOffsetY * stageScanDirectionY) |
| 215 | assignment | 값을 대상에 대입합니다: alignScannerOffset = (alignScannerOffset.X * alignOffsetScale, alignScannerOffset.Y * alignOffsetScale) |
| 216 | assignment | 값을 대상에 대입합니다: reviewScannerOffset = (reviewScannerOffset.X * reviewOffsetScale, reviewScannerOffset.Y * reviewOffsetScale) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preparedShot.ScannerTransform.Apply(shiftOffsetX, 0.0) |
| 217 | local-declaration | 지역 변수를 선언합니다: var shiftScannerOffsetXOnly = preparedShot.ScannerTransform.Apply(shiftOffsetX, 0.0); |
| 217 | variable-initializer | 변수의 초기값을 지정합니다: shiftScannerOffsetXOnly = preparedShot.ScannerTransform.Apply(shiftOffsetX, 0.0) |
| 218 | local-declaration | 지역 변수를 선언합니다: var shiftScannerOffsetX = (scannerBase.X - noShiftScannerBase.X) + shiftScannerOffsetXOnly.X; |
| 218 | variable-initializer | 변수의 초기값을 지정합니다: shiftScannerOffsetX = (scannerBase.X - noShiftScannerBase.X) + shiftScannerOffsetXOnly.X |
| 219 | local-declaration | 지역 변수를 선언합니다: var shiftScannerOffsetY = (scannerBase.Y - noShiftScannerBase.Y) + shiftScannerOffsetXOnly.Y; |
| 219 | variable-initializer | 변수의 초기값을 지정합니다: shiftScannerOffsetY = (scannerBase.Y - noShiftScannerBase.Y) + shiftScannerOffsetXOnly.Y |
| 221 | local-declaration | 지역 변수를 선언합니다: var finalScannerOffsetX = preparedShot.DesignShot.RecipeOffsetX + headDefaultScannerOffset.X + firstBeamScannerOffset.X + reviewScannerOffset.X + alignScannerOffset.X; |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: finalScannerOffsetX = preparedShot.DesignShot.RecipeOffsetX + headDefaultScannerOffset.X + firstBeamScannerOffset.X + reviewScannerOffset.X + alignScannerOffset.X |
| 222 | local-declaration | 지역 변수를 선언합니다: var finalScannerOffsetY = preparedShot.DesignShot.RecipeOffsetY + headDefaultScannerOffset.Y + firstBeamScannerOffset.Y + reviewScannerOffset.Y + alignScannerOffset.Y; |
| 222 | variable-initializer | 변수의 초기값을 지정합니다: finalScannerOffsetY = preparedShot.DesignShot.RecipeOffsetY + headDefaultScannerOffset.Y + firstBeamScannerOffset.Y + reviewScannerOffset.Y + alignScannerOffset.Y |
| 223 | local-declaration | 지역 변수를 선언합니다: var scannerGx = scannerBase.X + finalScannerOffsetX + shiftScannerOffsetXOnly.X; |
| 223 | variable-initializer | 변수의 초기값을 지정합니다: scannerGx = scannerBase.X + finalScannerOffsetX + shiftScannerOffsetXOnly.X |
| 224 | local-declaration | 지역 변수를 선언합니다: var scannerGy = scannerBase.Y + finalScannerOffsetY + shiftScannerOffsetXOnly.Y; |
| 224 | variable-initializer | 변수의 초기값을 지정합니다: scannerGy = scannerBase.Y + finalScannerOffsetY + shiftScannerOffsetXOnly.Y |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(preparedShot.EncoderScale) |
| 225 | local-declaration | 지역 변수를 선언합니다: var encoderWaitPosition = stageWaitDistanceY * Math.Abs(preparedShot.EncoderScale) * stageScanDirectionY; |
| 225 | variable-initializer | 변수의 초기값을 지정합니다: encoderWaitPosition = stageWaitDistanceY * Math.Abs(preparedShot.EncoderScale) * stageScanDirectionY |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: calculatedShots.Add(new ST_HEAD_SHOT_POINT( preparedShot.Index + 1, preparedShot.DesignShot.ShotKey, preparedShot.HeadNo, preparedShot.DesignShot.CellNo, preparedShot.DesignShot.CellShotNo, preparedShot.DesignShot.GroupC… |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_HEAD_SHOT_POINT( preparedShot.Index + 1, preparedShot.DesignShot.ShotKey, preparedShot.HeadNo, preparedShot.DesignShot.CellNo, preparedShot.DesignShot.CellShotNo, preparedShot.DesignShot.GroupColumn, preparedShot.… |
| 257 | assignment | 값을 대상에 대입합니다: AlignOffsetX = preparedShot.DesignShot.AlignOffsetX |
| 257 | assignment | 값을 대상에 대입합니다: AlignOffsetY = preparedShot.DesignShot.AlignOffsetY |
| 257 | assignment | 값을 대상에 대입합니다: AlignScannerOffsetX = alignScannerOffset.X |
| 257 | assignment | 값을 대상에 대입합니다: AlignScannerOffsetY = alignScannerOffset.Y |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OrderShots(calculatedShots, stageScanDirectionY).Select(SelectItem).ToArray() |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OrderShots(calculatedShots, stageScanDirectionY).Select(SelectItem) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OrderShots(calculatedShots, stageScanDirectionY) |
| 268 | local-declaration | 지역 변수를 선언합니다: var shots = OrderShots(calculatedShots, stageScanDirectionY).Select(SelectItem).ToArray(); |
| 268 | variable-initializer | 변수의 초기값을 지정합니다: shots = OrderShots(calculatedShots, stageScanDirectionY).Select(SelectItem).ToArray() |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SHOT_COORDINATE_PLAN(headCount, cellCount, glassSizeX, glassSizeY, encoderScale, shots) |
| 269 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_SHOT_COORDINATE_PLAN(headCount, cellCount, glassSizeX, glassSizeY, encoderScale, shots); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCore"]
 N0["L33 if"]
 M -->|포함| N0
 N1["L39 if"]
 M -->|포함| N1
 N2["L41 if"]
 N1 -->|포함| N2
 N3["L43 if"]
 N1 -->|포함| N3
 N4["L57 if"]
 M -->|포함| N4
 N5["L61 if"]
 N4 -->|포함| N5
 N6["L63 if"]
 N4 -->|포함| N6
 N7["L85 for"]
 M -->|포함| N7
 N8["L93 if"]
 N7 -->|포함| N8
 N9["L96 if"]
 N8 -->|포함| N9
 N10["L99 if"]
 N9 -->|포함| N10
 N11["L104 if"]
 N8 -->|포함| N11
 N12["L109 if"]
 N11 -->|포함| N12
 N13["L113 if"]
 N7 -->|포함| N13
 N14["L120 if"]
 N7 -->|포함| N14
 N15["L152 if"]
 M -->|포함| N15
 N16["L159 if"]
 M -->|포함| N16
 N17["L163 for"]
 N16 -->|포함| N17
 N18["L167 if"]
 N17 -->|포함| N18
 N19["L172 else"]
 N18 -->|포함| N19
 N20["L172 if"]
 N18 -->|포함| N20
 N21["L185 for"]
 M -->|포함| N21
 N22["L190 if"]
 N21 -->|포함| N22
 N23["L195 if"]
 N21 -->|포함| N23
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsProcessingHead` · L46–46

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool IsProcessingHead(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| head | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L104-L104) | IsProcessingHead | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L104-L104) | IsProcessingHead | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 46 | activeHeadSet.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 46 | selectedHeads.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<int>.Contains(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeadSet.Contains(head) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedHeads.Contains(head) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L260–266

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:260–266](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L260-L266)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT SelectItem(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |
| index | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 262 | return | 호출자에게 값 또는 제어를 반환합니다: return shot with { SequenceNo = index + 1 }; |
| 264 | assignment | 값을 대상에 대입합니다: SequenceNo = index + 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadOffsetScale` · L272–279

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:272–279](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L272-L279)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadOffsetScale(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L66-L66) | ReadOffsetScale | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L67-L67) | ReadOffsetScale | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 274 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 276 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 277 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var text) |
| 274 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(key, out var text)) |
| 275 | return | 호출자에게 값 또는 제어를 반환합니다: return 1.0; |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(text, NumberStyles.Integer, CultureInfo.InvariantCulture, out var percent) |
| 276 | if | 조건에 따라 분기합니다: if (!int.TryParse(text, NumberStyles.Integer, CultureInfo.InvariantCulture, out var percent) &#124;&#124; percent < 0) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{key}: 0 이상의 정수(%)를 입력해 주세요.") |
| 277 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{key}: 0 이상의 정수(%)를 입력해 주세요."); |
| 278 | return | 호출자에게 값 또는 제어를 반환합니다: return percent / 100.0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadOffsetScale"]
 N0["L274 if"]
 M -->|포함| N0
 N1["L276 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildDesignShots` · L283–289

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:283–289](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L283-L289)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:733–733](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L733-L733) | CShotCoordinatePlanBuilder.BuildDesignShots | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:757–757](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L757-L757) | CShotCoordinatePlanBuilder.BuildDesignShots | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs:340–340](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L340-L340) | CShotCoordinatePlanBuilder.BuildDesignShots | False |
| [tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L29-L29) | CShotCoordinatePlanBuilder.BuildDesignShots | False |
| [tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs#L119-L119) | CShotCoordinatePlanBuilder.BuildDesignShots | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L36-L36) | CShotCoordinatePlanBuilder.BuildDesignShots | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 285 | ReadInt | resolved | int Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:639 |
| 287 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 288 | BuildDesignShots | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:291 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, 0, "MAX_CELL_NUMBER") |
| 285 | local-declaration | 지역 변수를 선언합니다: var cellCount = ReadInt(parameters, 0, "MAX_CELL_NUMBER"); |
| 285 | variable-initializer | 변수의 초기값을 지정합니다: cellCount = ReadInt(parameters, 0, "MAX_CELL_NUMBER") |
| 286 | if | 조건에 따라 분기합니다: if (cellCount < CCellPatternCalculator.MinCellCount) |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("MAX_CELL_NUMBER must be greater than or equal to 1.") |
| 287 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("MAX_CELL_NUMBER must be greater than or equal to 1."); |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildDesignShots(parameters, cellCount) |
| 288 | return | 호출자에게 값 또는 제어를 반환합니다: return BuildDesignShots(parameters, cellCount); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildDesignShots"]
 N0["L286 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildDesignShots` · L291–362

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:291–362](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L291-L362)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| cellCount | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L68-L68) | BuildDesignShots | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:288–288](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L288-L288) | BuildDesignShots | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 293 | CAlignKeyMarginSettings.Read | resolved | Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS Drilling.Common.Managers.CAlignKeyMarginSettings.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Managers/CAlignKeyMarginSettings.cs:21 |
| 294 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 295 | ReadInt | resolved | int Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:639 |
| 296 | CRecipeModelPixelCountReader.ReadModelTypeCount | resolved | int Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadModelTypeCount(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CCellPatternCalculator.cs:428 |
| 297 | new List<ST_DESIGN_SHOT_POINT> | resolved | System.Collections.Generic.List<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>.List() |
| 301 | HasOffsets | resolved | bool HasOffsets(string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:300 |
| 302 | HasOffsets | resolved | bool HasOffsets(string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:300 |
| 303 | HasOffsets | resolved | bool HasOffsets(string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:300 |
| 306 | CRecipeModelPixelCountReader.ReadCellModelType | resolved | int Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadCellModelType(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:433 |
| 307 | CRecipeModelPixelCountReader.ReadPatternForModel | resolved | Drilling.Common.Recipe.ST_RECIPE_MODEL_PATTERN Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadPatternForModel(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:455 |
| 308 | CCellPatternCalculator.Calculate | resolved | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT Drilling.Common.Recipe.CCellPatternCalculator.Calculate(Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION) · Drilling.Common/Recipe/CCellPatternCalculator.cs:65 |
| 308 | new ST_CELL_PATTERN_DEFINITION | resolved | Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION.ST_CELL_PATTERN_DEFINITION(int, double, double, double, double, int, int, int, int, double, double) · Drilling.Common/Recipe/CCellPatternCalculator.cs:277 |
| 310 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 311 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 312 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 323 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 329 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 334 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 335 | .Index.Find | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? Drilling.Common.Recipe.CReviewOffsetIndex.Find(int, string) · Drilling.Common/Recipe/CReviewOffsetIndex.cs:13 |
| 340 | designShots.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>.Add(Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT) |
| 340 | new ST_DESIGN_SHOT_POINT | resolved | Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT.ST_DESIGN_SHOT_POINT(string, int, int, int, int, int, int, double, double, double, double, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1490 |
| 341 | ToShotKey | resolved | string Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ToShotKey(int, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:598 |
| 350 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 351 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 352 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 353 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 354 | CAlignShotOffsetData.ReadValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.ReadValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:716 |
| 355 | CAlignShotOffsetData.ReadValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.ReadValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:716 |
| 357 | CReviewOffsetData.IsDesignCoordinate | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.IsDesignCoordinate(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1303 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignKeyMarginSettings.Read(parameters) |
| 293 | local-declaration | 지역 변수를 선언합니다: var alignKeyMargins = CAlignKeyMarginSettings.Read(parameters); |
| 293 | variable-initializer | 변수의 초기값을 지정합니다: alignKeyMargins = CAlignKeyMarginSettings.Read(parameters) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.09, "PIXEL_SIZE") |
| 294 | local-declaration | 지역 변수를 선언합니다: var pixelSize = ReadDouble(parameters, 0.09, "PIXEL_SIZE"); |
| 294 | variable-initializer | 변수의 초기값을 지정합니다: pixelSize = ReadDouble(parameters, 0.09, "PIXEL_SIZE") |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, 1, "SPLITED_BEAM_COUNT") |
| 295 | local-declaration | 지역 변수를 선언합니다: var splitBeamCount = ReadInt(parameters, 1, "SPLITED_BEAM_COUNT"); |
| 295 | variable-initializer | 변수의 초기값을 지정합니다: splitBeamCount = ReadInt(parameters, 1, "SPLITED_BEAM_COUNT") |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadModelTypeCount(parameters) |
| 296 | local-declaration | 지역 변수를 선언합니다: var modelTypeCount = CRecipeModelPixelCountReader.ReadModelTypeCount(parameters); |
| 296 | variable-initializer | 변수의 초기값을 지정합니다: modelTypeCount = CRecipeModelPixelCountReader.ReadModelTypeCount(parameters) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_DESIGN_SHOT_POINT>() |
| 297 | local-declaration | 지역 변수를 선언합니다: var designShots = new List<ST_DESIGN_SHOT_POINT>(); |
| 297 | variable-initializer | 변수의 초기값을 지정합니다: designShots = new List<ST_DESIGN_SHOT_POINT>() |
| 298 | local-declaration | 지역 변수를 선언합니다: var indexed = parameters as CIndexedReviewParameters; |
| 298 | variable-initializer | 변수의 초기값을 지정합니다: indexed = parameters as CIndexedReviewParameters |
| 299 | local-declaration | 지역 변수를 선언합니다: var settings = indexed?.Settings ?? parameters; |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: settings = indexed?.Settings ?? parameters |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasOffsets("_RECIPE_OFFSET_") |
| 301 | local-declaration | 지역 변수를 선언합니다: var hasRecipe = HasOffsets("_RECIPE_OFFSET_"); |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: hasRecipe = HasOffsets("_RECIPE_OFFSET_") |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasOffsets("_ALIGN_OFFSET_") |
| 302 | local-declaration | 지역 변수를 선언합니다: var hasAlign = HasOffsets("_ALIGN_OFFSET_"); |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: hasAlign = HasOffsets("_ALIGN_OFFSET_") |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasOffsets("_REVIEW_OFFSET_") |
| 303 | local-declaration | 지역 변수를 선언합니다: var hasLegacyReview = indexed is null && HasOffsets("_REVIEW_OFFSET_"); |
| 303 | variable-initializer | 변수의 초기값을 지정합니다: hasLegacyReview = indexed is null && HasOffsets("_REVIEW_OFFSET_") |
| 304 | variable-initializer | 변수의 초기값을 지정합니다: cellNo = 1 |
| 304 | for | 초기화·조건·증감이 있는 반복입니다: for (var cellNo = 1; cellNo <= cellCount; cellNo++) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadCellModelType(parameters, cellNo, modelTypeCount) |
| 306 | local-declaration | 지역 변수를 선언합니다: var modelType = CRecipeModelPixelCountReader.ReadCellModelType(parameters, cellNo, modelTypeCount); |
| 306 | variable-initializer | 변수의 초기값을 지정합니다: modelType = CRecipeModelPixelCountReader.ReadCellModelType(parameters, cellNo, modelTypeCount) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadPatternForModel(parameters, modelType) |
| 307 | local-declaration | 지역 변수를 선언합니다: var modelPattern = CRecipeModelPixelCountReader.ReadPatternForModel(parameters, modelType); |
| 307 | variable-initializer | 변수의 초기값을 지정합니다: modelPattern = CRecipeModelPixelCountReader.ReadPatternForModel(parameters, modelType) |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPatternCalculator.Calculate(new ST_CELL_PATTERN_DEFINITION( cellNo, ReadDouble(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_X"), ReadDouble(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_Y"), ReadDouble(pa… |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CELL_PATTERN_DEFINITION( cellNo, ReadDouble(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_X"), ReadDouble(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_Y"), ReadDouble(parameters, 0.0, $"CELL{cellNo}_ROT… |
| 308 | local-declaration | 지역 변수를 선언합니다: var result = CCellPatternCalculator.Calculate(new ST_CELL_PATTERN_DEFINITION( cellNo, ReadDouble(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_X"), ReadDouble(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_Y"), ReadDouble |
| 308 | variable-initializer | 변수의 초기값을 지정합니다: result = CCellPatternCalculator.Calculate(new ST_CELL_PATTERN_DEFINITION( cellNo, ReadDouble(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_X"), ReadDouble(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_Y"), ReadDouble(par |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_X") |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_Y") |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"CELL{cellNo}_ROTATION") |
| 321 | if | 조건에 따라 분기합니다: if (!result.IsValid) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(result.ValidationMessage) |
| 323 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(result.ValidationMessage); |
| 326 | local-declaration | 지역 변수를 선언합니다: var totalShotGroupCount = (long)designShots.Count + result.ShotCenters.Count; |
| 326 | variable-initializer | 변수의 초기값을 지정합니다: totalShotGroupCount = (long)designShots.Count + result.ShotCenters.Count |
| 327 | if | 조건에 따라 분기합니다: if (totalShotGroupCount > CCellPatternCalculator.MaxTotalShotGroupCount) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Shot Group Count {totalShotGroupCount:N0} exceeds the total limit " + $"{CCellPatternCalculator.MaxTotalShotGroupCount:N0}.") |
| 329 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Shot Group Count {totalShotGroupCount:N0} exceeds the total limit " + $"{CCellPatternCalculator.MaxTotalShotGroupCount:N0}."); |
| 332 | foreach | 컬렉션 요소를 순회합니다: foreach (var shotCenter in result.ShotCenters) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(shotCenter.CellShotNo, result.GroupCountX) |
| 334 | local-declaration | 지역 변수를 선언합니다: var shotGroupName = CReviewShotNameFormatter.ToMatrixName(shotCenter.CellShotNo, result.GroupCountX); |
| 334 | variable-initializer | 변수의 초기값을 지정합니다: shotGroupName = CReviewShotNameFormatter.ToMatrixName(shotCenter.CellShotNo, result.GroupCountX) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Index.Find(cellNo, shotGroupName) |
| 335 | local-declaration | 지역 변수를 선언합니다: var row = indexed?.Index.Find(cellNo, shotGroupName); |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: row = indexed?.Index.Find(cellNo, shotGroupName) |
| 336 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipe ? $"CELL{cellNo}_{shotGroupName}_RECIPE_OFFSET_" : null |
| 336 | local-declaration | 지역 변수를 선언합니다: var recipeOffsetPrefix = hasRecipe ? $"CELL{cellNo}_{shotGroupName}_RECIPE_OFFSET_" : null; |
| 336 | variable-initializer | 변수의 초기값을 지정합니다: recipeOffsetPrefix = hasRecipe ? $"CELL{cellNo}_{shotGroupName}_RECIPE_OFFSET_" : null |
| 337 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasLegacyReview ? $"CELL{cellNo}_{shotGroupName}_REVIEW_OFFSET_" : null |
| 337 | local-declaration | 지역 변수를 선언합니다: var reviewOffsetPrefix = hasLegacyReview ? $"CELL{cellNo}_{shotGroupName}_REVIEW_OFFSET_" : null; |
| 337 | variable-initializer | 변수의 초기값을 지정합니다: reviewOffsetPrefix = hasLegacyReview ? $"CELL{cellNo}_{shotGroupName}_REVIEW_OFFSET_" : null |
| 338 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasAlign ? $"CELL{cellNo}_{shotGroupName}_ALIGN_OFFSET_" : null |
| 338 | local-declaration | 지역 변수를 선언합니다: var alignOffsetPrefix = hasAlign ? $"CELL{cellNo}_{shotGroupName}_ALIGN_OFFSET_" : null; |
| 338 | variable-initializer | 변수의 초기값을 지정합니다: alignOffsetPrefix = hasAlign ? $"CELL{cellNo}_{shotGroupName}_ALIGN_OFFSET_" : null |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: designShots.Add(new ST_DESIGN_SHOT_POINT( ToShotKey(cellNo, shotCenter.CellShotNo), cellNo, shotCenter.CellShotNo, shotCenter.GroupColumn, shotCenter.GroupRow, result.GroupCountX, result.GroupCountY, shotCenter.DesignX, … |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DESIGN_SHOT_POINT( ToShotKey(cellNo, shotCenter.CellShotNo), cellNo, shotCenter.CellShotNo, shotCenter.GroupColumn, shotCenter.GroupRow, result.GroupCountX, result.GroupCountY, shotCenter.DesignX, shotCenter.Desig… |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToShotKey(cellNo, shotCenter.CellShotNo) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(settings, 0.0, $"{recipeOffsetPrefix}X") |
| 350 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipe ? ReadDouble(settings, 0.0, $"{recipeOffsetPrefix}X") : 0 |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(settings, 0.0, $"{recipeOffsetPrefix}Y") |
| 351 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasRecipe ? ReadDouble(settings, 0.0, $"{recipeOffsetPrefix}Y") : 0 |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(settings, 0.0, $"{reviewOffsetPrefix}X") |
| 352 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasLegacyReview ? ReadDouble(settings, 0.0, $"{reviewOffsetPrefix}X") : row?.ReviewOffsetX ?? 0 |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(settings, 0.0, $"{reviewOffsetPrefix}Y") |
| 353 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasLegacyReview ? ReadDouble(settings, 0.0, $"{reviewOffsetPrefix}Y") : row?.ReviewOffsetY ?? 0 |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.ReadValue(settings, $"{alignOffsetPrefix}X") |
| 354 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasAlign ? CAlignShotOffsetData.ReadValue(settings, $"{alignOffsetPrefix}X") : 0 |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.ReadValue(settings, $"{alignOffsetPrefix}Y") |
| 355 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasAlign ? CAlignShotOffsetData.ReadValue(settings, $"{alignOffsetPrefix}Y") : 0 |
| 356 | assignment | 값을 대상에 대입합니다: ReviewOffsetIsDesign = reviewOffsetPrefix is not null ? CReviewOffsetData.IsDesignCoordinate(settings, reviewOffsetPrefix) : row?.IsDesignCoordinate ?? false |
| 356 | conditional-expression | 조건에 따라 결과식을 선택합니다: reviewOffsetPrefix is not null ? CReviewOffsetData.IsDesignCoordinate(settings, reviewOffsetPrefix) : row?.IsDesignCoordinate ?? false |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.IsDesignCoordinate(settings, reviewOffsetPrefix) |
| 361 | return | 호출자에게 값 또는 제어를 반환합니다: return designShots; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildDesignShots"]
 N0["L304 for"]
 M -->|포함| N0
 N1["L321 if"]
 N0 -->|포함| N1
 N2["L327 if"]
 N0 -->|포함| N2
 N3["L332 foreach"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `HasOffsets` · L300–300

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:300–300](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L300-L300)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool HasOffsets(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| marker | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L301-L301) | HasOffsets | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L302-L302) | HasOffsets | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L303-L303) | HasOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 300 | settings.Keys.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 300 | key.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.Keys.Any(key => key.Contains(marker, StringComparison.OrdinalIgnoreCase)) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Contains(marker, StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OrderShots` · L364–427

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:364–427](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L364-L427)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.OrderShots(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shots | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> | None | False /  |
| stageScanDirectionY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L268-L268) | OrderShots | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 371 | shots.GroupBy(SelectGroupKey).ToArray | resolved | System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>>.ToArray<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>>() |
| 371 | shots.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.GroupBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, double>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, double>) |
| 382 | (stageScanDirectionY < 0.0 ? rows.OrderByDescending(SelectDescendingRowKey) : rows.OrderBy(SelectAscendingRowKey)).ToArray | resolved | System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>[] System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>>.ToArray<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>>() |
| 382 | rows.OrderByDescending | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>>.OrderByDescending<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, double>(System.Func<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, double>) |
| 382 | rows.OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>>.OrderBy<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, double>(System.Func<System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, double>) |
| 383 | new List<ST_HEAD_SHOT_POINT> | resolved | System.Collections.Generic.List<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.List(int) |
| 416 | row.GroupBy(SelectHeadNo).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>>.OrderBy<System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, int>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, int>) |
| 416 | row.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.GroupBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>) |
| 419 | headGroup.ToArray | resolved | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ToArray<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>() |
| 421 | UseScannerGyForMachiningSort | resolved | bool Drilling.Common.Recipe.CShotCoordinatePlanBuilder.UseScannerGyForMachiningSort(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:429 |
| 421 | headRowShots.OrderBy(SelectScannerGy).ThenBy(SelectCellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ThenBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>) |
| 421 | headRowShots.OrderBy(SelectScannerGy).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ThenBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>) |
| 421 | headRowShots.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.OrderBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, double>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, double>) |
| 421 | headRowShots.OrderBy(SelectScannerGx).ThenBy(SelectCellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ThenBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>) |
| 421 | headRowShots.OrderBy(SelectScannerGx).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ThenBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>) |
| 421 | headRowShots.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.OrderBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, double>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, double>) |
| 422 | orderedShots.AddRange | resolved | void System.Collections.Generic.List<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.AddRange(System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shots.GroupBy(SelectGroupKey).ToArray() |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shots.GroupBy(SelectGroupKey) |
| 371 | local-declaration | 지역 변수를 선언합니다: var rows = shots.GroupBy(SelectGroupKey).ToArray(); |
| 371 | variable-initializer | 변수의 초기값을 지정합니다: rows = shots.GroupBy(SelectGroupKey).ToArray() |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (stageScanDirectionY < 0.0 ? rows.OrderByDescending(SelectDescendingRowKey) : rows.OrderBy(SelectAscendingRowKey)).ToArray() |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.OrderByDescending(SelectDescendingRowKey) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.OrderBy(SelectAscendingRowKey) |
| 382 | conditional-expression | 조건에 따라 결과식을 선택합니다: stageScanDirectionY < 0.0 ? rows.OrderByDescending(SelectDescendingRowKey) : rows.OrderBy(SelectAscendingRowKey) |
| 382 | local-declaration | 지역 변수를 선언합니다: var orderedRows = (stageScanDirectionY < 0.0 ? rows.OrderByDescending(SelectDescendingRowKey) : rows.OrderBy(SelectAscendingRowKey)).ToArray(); |
| 382 | variable-initializer | 변수의 초기값을 지정합니다: orderedRows = (stageScanDirectionY < 0.0 ? rows.OrderByDescending(SelectDescendingRowKey) : rows.OrderBy(SelectAscendingRowKey)).ToArray() |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_HEAD_SHOT_POINT>(shots.Count) |
| 383 | local-declaration | 지역 변수를 선언합니다: var orderedShots = new List<ST_HEAD_SHOT_POINT>(shots.Count); |
| 383 | variable-initializer | 변수의 초기값을 지정합니다: orderedShots = new List<ST_HEAD_SHOT_POINT>(shots.Count) |
| 414 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in orderedRows) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.GroupBy(SelectHeadNo).OrderBy(SelectHeadGroupKey) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.GroupBy(SelectHeadNo) |
| 416 | local-declaration | 지역 변수를 선언합니다: var headGroups = row.GroupBy(SelectHeadNo).OrderBy(SelectHeadGroupKey); |
| 416 | variable-initializer | 변수의 초기값을 지정합니다: headGroups = row.GroupBy(SelectHeadNo).OrderBy(SelectHeadGroupKey) |
| 417 | foreach | 컬렉션 요소를 순회합니다: foreach (var headGroup in headGroups) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headGroup.ToArray() |
| 419 | local-declaration | 지역 변수를 선언합니다: var headRowShots = headGroup.ToArray(); |
| 419 | variable-initializer | 변수의 초기값을 지정합니다: headRowShots = headGroup.ToArray() |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UseScannerGyForMachiningSort(headRowShots) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headRowShots.OrderBy(SelectScannerGy).ThenBy(SelectCellNo).ThenBy(SelectCellShotNo) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headRowShots.OrderBy(SelectScannerGy).ThenBy(SelectCellNo) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headRowShots.OrderBy(SelectScannerGy) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headRowShots.OrderBy(SelectScannerGx).ThenBy(SelectCellNo).ThenBy(SelectCellShotNo) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headRowShots.OrderBy(SelectScannerGx).ThenBy(SelectCellNo) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headRowShots.OrderBy(SelectScannerGx) |
| 421 | conditional-expression | 조건에 따라 결과식을 선택합니다: UseScannerGyForMachiningSort(headRowShots) ? headRowShots.OrderBy(SelectScannerGy).ThenBy(SelectCellNo).ThenBy(SelectCellShotNo) : headRowShots.OrderBy(SelectScannerGx).ThenBy(SelectCellNo).ThenBy(SelectCellShotNo) |
| 421 | local-declaration | 지역 변수를 선언합니다: var rowShots = UseScannerGyForMachiningSort(headRowShots) ? headRowShots.OrderBy(SelectScannerGy).ThenBy(SelectCellNo).ThenBy(SelectCellShotNo) : headRowShots.OrderBy(SelectScannerGx).ThenBy(SelectCellNo).ThenBy(SelectCellShotNo); |
| 421 | variable-initializer | 변수의 초기값을 지정합니다: rowShots = UseScannerGyForMachiningSort(headRowShots) ? headRowShots.OrderBy(SelectScannerGy).ThenBy(SelectCellNo).ThenBy(SelectCellShotNo) : headRowShots.OrderBy(SelectScannerGx).ThenBy(SelectCellNo).ThenBy(SelectCellShotNo) |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: orderedShots.AddRange(rowShots) |
| 426 | return | 호출자에게 값 또는 제어를 반환합니다: return orderedShots; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OrderShots"]
 N0["L414 foreach"]
 M -->|포함| N0
 N1["L417 foreach"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectGroupKey` · L366–369

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:366–369](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L366-L369)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double SelectGroupKey(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 368 | Math.Round | resolved | double System.Math.Round(double, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(shot.EncoderWaitPosition, 6) |
| 368 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Round(shot.EncoderWaitPosition, 6); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDescendingRowKey` · L372–375

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:372–375](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L372-L375)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double SelectDescendingRowKey(System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 374 | return | 호출자에게 값 또는 제어를 반환합니다: return row.Key; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAscendingRowKey` · L377–380

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:377–380](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L377-L380)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double SelectAscendingRowKey(System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Linq.IGrouping<double, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 379 | return | 호출자에게 값 또는 제어를 반환합니다: return row.Key; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectHeadNo` · L384–387

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:384–387](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L384-L387)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectHeadNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 386 | return | 호출자에게 값 또는 제어를 반환합니다: return shot.HeadNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectHeadGroupKey` · L389–392

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:389–392](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L389-L392)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectHeadGroupKey(System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headGroup | System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 391 | return | 호출자에게 값 또는 제어를 반환합니다: return headGroup.Key; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectScannerGx` · L394–397

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:394–397](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L394-L397)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double SelectScannerGx(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 396 | return | 호출자에게 값 또는 제어를 반환합니다: return shot.ScannerGx; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectScannerGy` · L399–402

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:399–402](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L399-L402)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double SelectScannerGy(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 401 | return | 호출자에게 값 또는 제어를 반환합니다: return shot.ScannerGy; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectCellNo` · L404–407

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:404–407](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L404-L407)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectCellNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 406 | return | 호출자에게 값 또는 제어를 반환합니다: return shot.CellNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectCellShotNo` · L409–412

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:409–412](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L409-L412)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectCellShotNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 411 | return | 호출자에게 값 또는 제어를 반환합니다: return shot.CellShotNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UseScannerGyForMachiningSort` · L429–450

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:429–450](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L429-L450)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CShotCoordinatePlanBuilder.UseScannerGyForMachiningSort(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shots | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:421–421](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L421-L421) | UseScannerGyForMachiningSort | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 443 | Math.Min | resolved | double System.Math.Min(double, double) |
| 444 | Math.Max | resolved | double System.Math.Max(double, double) |
| 445 | Math.Min | resolved | double System.Math.Min(double, double) |
| 446 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 431 | if | 조건에 따라 분기합니다: if (shots.Count <= 1) |
| 433 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 436 | local-declaration | 지역 변수를 선언합니다: var minGx = shots[0].ScannerGx; |
| 436 | variable-initializer | 변수의 초기값을 지정합니다: minGx = shots[0].ScannerGx |
| 437 | local-declaration | 지역 변수를 선언합니다: var maxGx = shots[0].ScannerGx; |
| 437 | variable-initializer | 변수의 초기값을 지정합니다: maxGx = shots[0].ScannerGx |
| 438 | local-declaration | 지역 변수를 선언합니다: var minGy = shots[0].ScannerGy; |
| 438 | variable-initializer | 변수의 초기값을 지정합니다: minGy = shots[0].ScannerGy |
| 439 | local-declaration | 지역 변수를 선언합니다: var maxGy = shots[0].ScannerGy; |
| 439 | variable-initializer | 변수의 초기값을 지정합니다: maxGy = shots[0].ScannerGy |
| 440 | variable-initializer | 변수의 초기값을 지정합니다: index = 1 |
| 440 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 1; index < shots.Count; index++) |
| 442 | local-declaration | 지역 변수를 선언합니다: var shot = shots[index]; |
| 442 | variable-initializer | 변수의 초기값을 지정합니다: shot = shots[index] |
| 443 | assignment | 값을 대상에 대입합니다: minGx = Math.Min(minGx, shot.ScannerGx) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(minGx, shot.ScannerGx) |
| 444 | assignment | 값을 대상에 대입합니다: maxGx = Math.Max(maxGx, shot.ScannerGx) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(maxGx, shot.ScannerGx) |
| 445 | assignment | 값을 대상에 대입합니다: minGy = Math.Min(minGy, shot.ScannerGy) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(minGy, shot.ScannerGy) |
| 446 | assignment | 값을 대상에 대입합니다: maxGy = Math.Max(maxGy, shot.ScannerGy) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(maxGy, shot.ScannerGy) |
| 449 | return | 호출자에게 값 또는 제어를 반환합니다: return maxGy - minGy > maxGx - minGx; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UseScannerGyForMachiningSort"]
 N0["L431 if"]
 M -->|포함| N0
 N1["L440 for"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AssignHeadNo` · L456–472

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:456–472](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L456-L472)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CShotCoordinatePlanBuilder.AssignHeadNo(double, Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField[], int[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| designX | double | None | False /  |
| fields | Drilling.Common.Recipe.CShotCoordinatePlanBuilder.HeadField[] | None | False /  |
| counts | int[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L92-L92) | AssignHeadNo | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L98-L98) | AssignHeadNo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 464 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 459 | local-declaration | 지역 변수를 선언합니다: int best = 0; |
| 459 | variable-initializer | 변수의 초기값을 지정합니다: best = 0 |
| 460 | local-declaration | 지역 변수를 선언합니다: double nearest = 0; |
| 460 | variable-initializer | 변수의 초기값을 지정합니다: nearest = 0 |
| 461 | foreach | 컬렉션 요소를 순회합니다: foreach (var field in fields) |
| 463 | continue | 다음 반복으로 진행합니다: continue; |
| 463 | if | 조건에 따라 분기합니다: if (!(designX >= field.Left && designX <= field.Right)) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(designX - field.Center) |
| 464 | local-declaration | 지역 변수를 선언합니다: var distance = Math.Abs(designX - field.Center); |
| 464 | variable-initializer | 변수의 초기값을 지정합니다: distance = Math.Abs(designX - field.Center) |
| 465 | if | 조건에 따라 분기합니다: if (best == 0 &#124;&#124; distance < nearest &#124;&#124; (distance == nearest && counts[field.Number] < counts[best])) |
| 467 | assignment | 값을 대상에 대입합니다: best = field.Number |
| 468 | assignment | 값을 대상에 대입합니다: nearest = distance |
| 471 | return | 호출자에게 값 또는 제어를 반환합니다: return best; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AssignHeadNo"]
 N0["L461 foreach"]
 M -->|포함| N0
 N1["L463 if"]
 N0 -->|포함| N1
 N2["L465 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildActiveHeadNumbers` · L474–491

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:474–491](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L474-L491)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildActiveHeadNumbers(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headCount | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L38-L38) | BuildActiveHeadNumbers | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 476 | new List<int> | resolved | System.Collections.Generic.List<int>.List(int) |
| 479 | ReadHeadUse | resolved | bool Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadUse(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:493 |
| 481 | activeHeadNos.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |
| 487 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>(headCount) |
| 476 | local-declaration | 지역 변수를 선언합니다: var activeHeadNos = new List<int>(headCount); |
| 476 | variable-initializer | 변수의 초기값을 지정합니다: activeHeadNos = new List<int>(headCount) |
| 477 | variable-initializer | 변수의 초기값을 지정합니다: headNo = 1 |
| 477 | for | 초기화·조건·증감이 있는 반복입니다: for (var headNo = 1; headNo <= headCount; headNo++) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadUse(parameters, headNo) |
| 479 | if | 조건에 따라 분기합니다: if (ReadHeadUse(parameters, headNo)) |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeadNos.Add(headNo) |
| 485 | if | 조건에 따라 분기합니다: if (activeHeadNos.Count == 0) |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("At least one head must be enabled. Check Hxx_USE option settings.") |
| 487 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("At least one head must be enabled. Check Hxx_USE option settings."); |
| 490 | return | 호출자에게 값 또는 제어를 반환합니다: return activeHeadNos; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildActiveHeadNumbers"]
 N0["L477 for"]
 M -->|포함| N0
 N1["L479 if"]
 N0 -->|포함| N1
 N2["L485 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadUse` · L493–496

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:493–496](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L493-L496)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadUse(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:479–479](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L479-L479) | ReadHeadUse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 495 | ReadBool | resolved | bool Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:667 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(parameters, true, $"H{headNo:00}_USE") |
| 495 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadBool(parameters, true, $"H{headNo:00}_USE"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadCenterX` · L498–505

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:498–505](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L498-L505)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadCenterX(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |
| akMarginX | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L73-L73) | ReadHeadCenterX | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 502 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 503 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 500 | local-declaration | 지역 변수를 선언합니다: const double fallbackHead1PositionX = -5.0; |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: fallbackHead1PositionX = -5.0 |
| 501 | local-declaration | 지역 변수를 선언합니다: const double fallbackHeadGapX = 200.0; |
| 501 | variable-initializer | 변수의 초기값을 지정합니다: fallbackHeadGapX = 200.0 |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, fallbackHead1PositionX, "H01_AK_POSITION_X") |
| 502 | local-declaration | 지역 변수를 선언합니다: var head1PositionX = ReadDouble(parameters, fallbackHead1PositionX, "H01_AK_POSITION_X"); |
| 502 | variable-initializer | 변수의 초기값을 지정합니다: head1PositionX = ReadDouble(parameters, fallbackHead1PositionX, "H01_AK_POSITION_X") |
| 503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, fallbackHeadGapX, "HeadGapX") |
| 503 | local-declaration | 지역 변수를 선언합니다: var headGapX = ReadDouble(parameters, fallbackHeadGapX, "HeadGapX"); |
| 503 | variable-initializer | 변수의 초기값을 지정합니다: headGapX = ReadDouble(parameters, fallbackHeadGapX, "HeadGapX") |
| 504 | return | 호출자에게 값 또는 제어를 반환합니다: return akMarginX + head1PositionX + ((headNo - 1) * headGapX); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadCenterY` · L507–518

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:507–518](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L507-L518)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadCenterY(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L125-L125) | ReadHeadCenterY | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 509 | ReadNullableDouble | resolved | double? Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadNullableDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:621 |
| 515 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 516 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadNullableDouble(parameters, $"H{headNo:00}_AK_POSITION_Y") |
| 509 | local-declaration | 지역 변수를 선언합니다: var explicitHeadY = ReadNullableDouble(parameters, $"H{headNo:00}_AK_POSITION_Y"); |
| 509 | variable-initializer | 변수의 초기값을 지정합니다: explicitHeadY = ReadNullableDouble(parameters, $"H{headNo:00}_AK_POSITION_Y") |
| 510 | if | 조건에 따라 분기합니다: if (explicitHeadY.HasValue) |
| 512 | return | 호출자에게 값 또는 제어를 반환합니다: return explicitHeadY.Value; |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, "REVIEW_TO_HEAD1_GAP_Y") |
| 515 | local-declaration | 지역 변수를 선언합니다: var head1CenterY = ReadDouble(parameters, 0.0, "REVIEW_TO_HEAD1_GAP_Y"); |
| 515 | variable-initializer | 변수의 초기값을 지정합니다: head1CenterY = ReadDouble(parameters, 0.0, "REVIEW_TO_HEAD1_GAP_Y") |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, "HeadGapY") |
| 516 | local-declaration | 지역 변수를 선언합니다: var headGapY = ReadDouble(parameters, 0.0, "HeadGapY"); |
| 516 | variable-initializer | 변수의 초기값을 지정합니다: headGapY = ReadDouble(parameters, 0.0, "HeadGapY") |
| 517 | conditional-expression | 조건에 따라 결과식을 선택합니다: headNo % 2 == 0 ? head1CenterY + headGapY : head1CenterY |
| 517 | return | 호출자에게 값 또는 제어를 반환합니다: return headNo % 2 == 0 ? head1CenterY + headGapY : head1CenterY; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadHeadCenterY"]
 N0["L510 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadDefaultOffset` · L520–523

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:520–523](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L520-L523)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadDefaultOffset(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |
| axis | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L126-L126) | ReadHeadDefaultOffset | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L126-L126) | ReadHeadDefaultOffset | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 522 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"H{headNo:00}_DEFAULT_OFFSET_{axis}") |
| 522 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadDouble(parameters, 0.0, $"H{headNo:00}_DEFAULT_OFFSET_{axis}"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadFirstBeamOffset` · L525–528

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:525–528](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L525-L528)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadFirstBeamOffset(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |
| axis | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L127-L127) | ReadFirstBeamOffset | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L127-L127) | ReadFirstBeamOffset | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 527 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"H{headNo:00}_FIRST_BEAM_OFFSET_{axis}") |
| 527 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadDouble(parameters, 0.0, $"H{headNo:00}_FIRST_BEAM_OFFSET_{axis}"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadEncoderScale` · L530–533

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:530–533](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L530-L533)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadHeadEncoderScale(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |
| defaultValue | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L128-L128) | ReadHeadEncoderScale | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 532 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, defaultValue, $"H{headNo:00}_ENCODER_SCALE", "SCAN_ENCODER_SCALE") |
| 532 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadDouble(parameters, defaultValue, $"H{headNo:00}_ENCODER_SCALE", "SCAN_ENCODER_SCALE"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConvertRecipeYToStageY` · L535–538

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:535–538](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L535-L538)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ConvertRecipeYToStageY(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L131-L131) | ConvertRecipeYToStageY | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L206-L206) | ConvertRecipeYToStageY | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L207-L207) | ConvertRecipeYToStageY | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 537 | return | 호출자에게 값 또는 제어를 반환합니다: return -recipeY; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyScannerAxis` · L540–543

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:540–543](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L540-L543)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ApplyScannerAxis(double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| designPosition | double | None | False /  |
| stageStartPosition | double | None | False /  |
| offset | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L200-L200) | ApplyScannerAxis | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 542 | return | 호출자에게 값 또는 제어를 반환합니다: return (designPosition - stageStartPosition) + offset; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadScannerReferenceOffsetX` · L545–550

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:545–550](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L545-L550)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadScannerReferenceOffsetX(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L54-L54) | ReadScannerReferenceOffsetX | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 547 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |
| 548 | ReadDouble | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, "ESC_EDGE_TO_GLASS_EDGE", "ESC_EDGE_TO_GLASS_EDGE_X") |
| 547 | local-declaration | 지역 변수를 선언합니다: var escEdgeToGlassEdge = ReadDouble(parameters, 0.0, "ESC_EDGE_TO_GLASS_EDGE", "ESC_EDGE_TO_GLASS_EDGE_X"); |
| 547 | variable-initializer | 변수의 초기값을 지정합니다: escEdgeToGlassEdge = ReadDouble(parameters, 0.0, "ESC_EDGE_TO_GLASS_EDGE", "ESC_EDGE_TO_GLASS_EDGE_X") |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, "GLASS_CENTER_TO_SCANNER_CENTER", "GLASS_CENTER_TO_SCANNER_CENTER_X") |
| 548 | local-declaration | 지역 변수를 선언합니다: var glassCenterToScannerCenter = ReadDouble(parameters, 0.0, "GLASS_CENTER_TO_SCANNER_CENTER", "GLASS_CENTER_TO_SCANNER_CENTER_X"); |
| 548 | variable-initializer | 변수의 초기값을 지정합니다: glassCenterToScannerCenter = ReadDouble(parameters, 0.0, "GLASS_CENTER_TO_SCANNER_CENTER", "GLASS_CENTER_TO_SCANNER_CENTER_X") |
| 549 | return | 호출자에게 값 또는 제어를 반환합니다: return escEdgeToGlassEdge + glassCenterToScannerCenter; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDirection` · L552–586

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:552–586](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L552-L586)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | double | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L51-L51) | ReadDirection | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1354–1354](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1354-L1354) | CShotCoordinatePlanBuilder.ReadDirection | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1383–1383](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1383-L1383) | CShotCoordinatePlanBuilder.ReadDirection | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1402–1402](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1402-L1402) | CShotCoordinatePlanBuilder.ReadDirection | False |
| [Drilling.Common/Review/CReviewManager.cs:551–551](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L551-L551) | CShotCoordinatePlanBuilder.ReadDirection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 559 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 561 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 561 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 566 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 566 | value.Trim | resolved | string string.Trim() |
| 567 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 569 | NormalizeDirection | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.NormalizeDirection(double, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:588 |
| 582 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 585 | NormalizeDirection | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.NormalizeDirection(double, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:588 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(ShouldIncludeItem) |
| 559 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys.Where(ShouldIncludeItem)) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 561 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(key, out var value) &#124;&#124; string.IsNullOrWhiteSpace(value)) |
| 563 | continue | 다음 반복으로 진행합니다: continue; |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 566 | local-declaration | 지역 변수를 선언합니다: var normalized = value.Trim().ToUpperInvariant(); |
| 566 | variable-initializer | 변수의 초기값을 지정합니다: normalized = value.Trim().ToUpperInvariant() |
| 567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(normalized, NumberStyles.Any, CultureInfo.InvariantCulture, out var number) |
| 567 | if | 조건에 따라 분기합니다: if (double.TryParse(normalized, NumberStyles.Any, CultureInfo.InvariantCulture, out var number)) |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeDirection(number, key) |
| 569 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeDirection(number, key); |
| 572 | if | 조건에 따라 분기합니다: if (normalized is "-" or "-1" or "REVERSE" or "REV" or "NEGATIVE" or "MINUS") |
| 574 | return | 호출자에게 값 또는 제어를 반환합니다: return -1.0; |
| 577 | if | 조건에 따라 분기합니다: if (normalized is "+" or "+1" or "FORWARD" or "FWD" or "POSITIVE" or "PLUS") |
| 579 | return | 호출자에게 값 또는 제어를 반환합니다: return 1.0; |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Invalid direction value. {key}={value}") |
| 582 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Invalid direction value. {key}={value}"); |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeDirection(defaultValue, "DEFAULT_DIRECTION") |
| 585 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeDirection(defaultValue, "DEFAULT_DIRECTION"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDirection"]
 N0["L559 foreach"]
 M -->|포함| N0
 N1["L561 if"]
 N0 -->|포함| N1
 N2["L567 if"]
 N0 -->|포함| N2
 N3["L572 if"]
 N0 -->|포함| N3
 N4["L577 if"]
 N0 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L554–557

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:554–557](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L554-L557)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 556 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 556 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeDirection` · L588–596

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:588–596](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L588-L596)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.NormalizeDirection(double, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:569–569](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L569-L569) | NormalizeDirection | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:585–585](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L585-L585) | NormalizeDirection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 590 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 592 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 590 | if | 조건에 따라 분기합니다: if (!double.IsFinite(value) &#124;&#124; (value != -1.0 && value != 1.0)) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Direction setting {key} must be -1 or +1. Current value: {value}") |
| 592 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Direction setting {key} must be -1 or +1. Current value: {value}"); |
| 595 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeDirection"]
 N0["L590 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToShotKey` · L598–601

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:598–601](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L598-L601)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ToShotKey(int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cellNo | int | None | False /  |
| cellShotNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:341–341](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L341-L341) | ToShotKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 600 | Math.Max | resolved | int System.Math.Max(int, int) |
| 600 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, cellNo) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, cellShotNo) |
| 600 | return | 호출자에게 값 또는 제어를 반환합니다: return $"CELL{Math.Max(1, cellNo):000}_SHOT{Math.Max(1, cellShotNo):0000}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L603–619

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:603–619](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L603-L619)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | double | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L48-L48) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L49-L49) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L50-L50) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L52-L52) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L55-L55) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L56-L56) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L294-L294) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:310–310](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L310-L310) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:311–311](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L311-L311) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:312–312](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L312-L312) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:350–350](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L350-L350) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:351–351](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L351-L351) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:352–352](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L352-L352) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:353–353](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L353-L353) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:502–502](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L502-L502) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:503–503](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L503-L503) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:515–515](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L515-L515) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:516–516](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L516-L516) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:522–522](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L522-L522) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L527-L527) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:532–532](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L532-L532) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:547–547](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L547-L547) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:548–548](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L548-L548) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 610 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 612 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 612 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(ShouldIncludeItem) |
| 610 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys.Where(ShouldIncludeItem)) |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var result) |
| 612 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value) && double.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var result)) |
| 614 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |
| 618 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDouble"]
 N0["L610 foreach"]
 M -->|포함| N0
 N1["L612 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L605–608

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:605–608](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L605-L608)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 607 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 607 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadNullableDouble` · L621–637

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:621–637](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L621-L637)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadNullableDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L74-L74) | ReadNullableDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:509–509](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L509-L509) | ReadNullableDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 628 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 630 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 630 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(ShouldIncludeItem) |
| 628 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys.Where(ShouldIncludeItem)) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var result) |
| 630 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value) && double.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var result)) |
| 632 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |
| 636 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadNullableDouble"]
 N0["L628 foreach"]
 M -->|포함| N0
 N1["L630 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L623–626

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:623–626](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L623-L626)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 625 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 625 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadInt` · L639–665

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:639–665](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L639-L665)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | int | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L31-L31) | ReadInt | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L32-L32) | ReadInt | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L285-L285) | ReadInt | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L295-L295) | ReadInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 646 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 648 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 653 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 658 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 660 | Math.Round | resolved | double System.Math.Round(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(ShouldIncludeItem) |
| 646 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys.Where(ShouldIncludeItem)) |
| 648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 648 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(key, out var value)) |
| 650 | continue | 다음 반복으로 진행합니다: continue; |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var intResult) |
| 653 | if | 조건에 따라 분기합니다: if (int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var intResult)) |
| 655 | return | 호출자에게 값 또는 제어를 반환합니다: return intResult; |
| 658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var doubleResult) |
| 658 | if | 조건에 따라 분기합니다: if (double.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var doubleResult)) |
| 660 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(doubleResult) |
| 660 | return | 호출자에게 값 또는 제어를 반환합니다: return (int)Math.Round(doubleResult); |
| 664 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadInt"]
 N0["L646 foreach"]
 M -->|포함| N0
 N1["L648 if"]
 N0 -->|포함| N1
 N2["L653 if"]
 N0 -->|포함| N2
 N3["L658 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L641–644

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:641–644](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L641-L644)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 643 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 643 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBool` · L667–696

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:667–696](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L667-L696)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | bool | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:495–495](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L495-L495) | ReadBool | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 674 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 676 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 676 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 681 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 681 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(ShouldIncludeItem) |
| 674 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys.Where(ShouldIncludeItem)) |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 676 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(key, out var value) &#124;&#124; string.IsNullOrWhiteSpace(value)) |
| 678 | continue | 다음 반복으로 진행합니다: continue; |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 681 | local-declaration | 지역 변수를 선언합니다: var normalized = value.Trim().ToUpperInvariant(); |
| 681 | variable-initializer | 변수의 초기값을 지정합니다: normalized = value.Trim().ToUpperInvariant() |
| 682 | if | 조건에 따라 분기합니다: if (normalized is "1" or "Y" or "YES" or "TRUE" or "ON" or "USE") |
| 684 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 687 | if | 조건에 따라 분기합니다: if (normalized is "0" or "N" or "NO" or "FALSE" or "OFF" or "SKIP" or "UNUSEsc") |
| 689 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 692 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |
| 695 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadBool"]
 N0["L674 foreach"]
 M -->|포함| N0
 N1["L676 if"]
 N0 -->|포함| N1
 N2["L682 if"]
 N0 -->|포함| N2
 N3["L687 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L669–672

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:669–672](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L669-L672)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:230:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 671 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 671 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MaximumAbsoluteOffset` · L702–702

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:702–702](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L702-L702)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CAlignShotOffsetData.MaximumAbsoluteOffset |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 702 | variable-initializer | 변수의 초기값을 지정합니다: MaximumAbsoluteOffset = 100000 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ParameterPattern` · L703–703

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:703–703](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L703-L703)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.RegularExpressions.Regex Drilling.Common.Recipe.CAlignShotOffsetData.ParameterPattern |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Text.RegularExpressions.Regex |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 703 | new | resolved | System.Text.RegularExpressions.Regex.Regex(string, System.Text.RegularExpressions.RegexOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(@"^CELL[1-9][0-9]*_[A-Z]+[1-9][0-9]*_ALIGN_OFFSET_[XY]$", RegexOptions.Compiled &#124; RegexOptions.CultureInvariant &#124; RegexOptions.IgnoreCase) |
| 703 | variable-initializer | 변수의 초기값을 지정합니다: ParameterPattern = new(@"^CELL[1-9][0-9]*_[A-Z]+[1-9][0-9]*_ALIGN_OFFSET_[XY]$", RegexOptions.Compiled &#124; RegexOptions.CultureInvariant &#124; RegexOptions.IgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsParameterKey` · L704–704

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:704–704](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L704-L704)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CAlignShotOffsetData.IsParameterKey(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Correction/CAlignInterpolation.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Correction/CAlignInterpolation.cs#L367-L367) | CAlignShotOffsetData.IsParameterKey | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:766–766](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L766-L766) | IsParameterKey | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:791–791](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L791-L791) | IsParameterKey | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:825–825](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L825-L825) | IsParameterKey | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:773–773](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/JHMI/CJhmiRecipeFile.cs#L773-L773) | CAlignShotOffsetData.IsParameterKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 704 | ParameterPattern.IsMatch | resolved | bool System.Text.RegularExpressions.Regex.IsMatch(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParameterPattern.IsMatch(key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParameterKey` · L705–705

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:705–705](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L705-L705)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CAlignShotOffsetData.ParameterKey(int, string, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cellNo | int | None | False /  |
| shotName | string | None | False /  |
| axis | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:790–790](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L790-L790) | ParameterKey | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3052–3052](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3052-L3052) | CAlignShotOffsetData.ParameterKey | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3052–3052](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3052-L3052) | CAlignShotOffsetData.ParameterKey | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RoundValue` · L706–713

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:706–713](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L706-L713)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Correction/CAlignInterpolation.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Correction/CAlignInterpolation.cs#L171-L171) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:715–715](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L715-L715) | RoundValue | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:722–722](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L722-L722) | RoundValue | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:745–745](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L745-L745) | RoundValue | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:745–745](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L745-L745) | RoundValue | False |
| [Drilling.Common/Review/CAutoFineReviewCoordinator.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L138-L138) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.Common/Review/CAutoFineReviewCoordinator.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L138-L138) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L76-L76) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L77-L77) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L332-L332) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L333-L333) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3046–3046](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3046-L3046) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3046–3046](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3046-L3046) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3312–3312](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3312-L3312) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3312–3312](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3312-L3312) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6031–6031](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6031-L6031) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6032–6032](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6032-L6032) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6244–6244](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6244-L6244) | CAlignShotOffsetData.RoundValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7593–7593](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7593-L7593) | CAlignShotOffsetData.RoundValue | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L53-L53) | CAlignShotOffsetData.RoundValue | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L53-L53) | CAlignShotOffsetData.RoundValue | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L79-L79) | CAlignShotOffsetData.RoundValue | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L79-L79) | CAlignShotOffsetData.RoundValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 708 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 708 | Math.Abs | resolved | double System.Math.Abs(double) |
| 709 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 711 | Math.Round | resolved | decimal System.Math.Round(decimal, int, System.MidpointRounding) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value) |
| 708 | if | 조건에 따라 분기합니다: if (!double.IsFinite(value) &#124;&#124; Math.Abs(value) > MaximumAbsoluteOffset) |
| 709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Align Offset은 -100000~100000 mm 범위의 유한한 값이어야 합니다.") |
| 709 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Align Offset은 -100000~100000 mm 범위의 유한한 값이어야 합니다."); |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round((decimal)value, 3, MidpointRounding.AwayFromZero) |
| 711 | local-declaration | 지역 변수를 선언합니다: var rounded = (double)Math.Round((decimal)value, 3, MidpointRounding.AwayFromZero); |
| 711 | variable-initializer | 변수의 초기값을 지정합니다: rounded = (double)Math.Round((decimal)value, 3, MidpointRounding.AwayFromZero) |
| 712 | conditional-expression | 조건에 따라 결과식을 선택합니다: rounded == 0 ? 0 : rounded |
| 712 | return | 호출자에게 값 또는 제어를 반환합니다: return rounded == 0 ? 0 : rounded; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RoundValue"]
 N0["L708 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatValue` · L715–715

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:715–715](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L715-L715)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CAlignShotOffsetData.FormatValue(double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:793–793](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L793-L793) | FormatValue | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L191-L191) | CAlignShotOffsetData.FormatValue | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L365-L365) | CAlignShotOffsetData.FormatValue | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L367-L367) | CAlignShotOffsetData.FormatValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 715 | RoundValue(value).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 715 | RoundValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:706 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundValue(value).ToString("0.000", CultureInfo.InvariantCulture) |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundValue(value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadValue` · L716–723

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:716–723](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L716-L723)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CAlignShotOffsetData.ReadValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L354-L354) | CAlignShotOffsetData.ReadValue | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L355-L355) | CAlignShotOffsetData.ReadValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3052–3052](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3052-L3052) | CAlignShotOffsetData.ReadValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3052–3052](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3052-L3052) | CAlignShotOffsetData.ReadValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 718 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 720 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 720 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 720 | Math.Abs | resolved | double System.Math.Abs(double) |
| 721 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 722 | RoundValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:706 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var text) |
| 718 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(key, out var text)) |
| 719 | return | 호출자에게 값 또는 제어를 반환합니다: return 0; |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value) |
| 720 | if | 조건에 따라 분기합니다: if (!double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) &#124;&#124; !double.IsFinite(value) &#124;&#124; Math.Abs(value) > MaximumAbsoluteOffset) |
| 721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{key}의 Align Offset은 -100000~100000 mm 범위의 유한한 값이어야 합니다.") |
| 721 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{key}의 Align Offset은 -100000~100000 mm 범위의 유한한 값이어야 합니다."); |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundValue(value) |
| 722 | return | 호출자에게 값 또는 제어를 반환합니다: return RoundValue(value); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadValue"]
 N0["L718 if"]
 M -->|포함| N0
 N1["L720 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Calculate` · L725–749

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:725–749](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L725-L749)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET> Drilling.Common.Recipe.CAlignShotOffsetData.Calculate(Drilling.Common.Managers.ST_RECIPE_DEFINITION, Drilling.Common.Correction.CAlignInterpolation, Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |
| model | Drilling.Common.Correction.CAlignInterpolation | None | False /  |
| alignKeyMargins | Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Correction/CAlignInterpolation.cs:339–339](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Correction/CAlignInterpolation.cs#L339-L339) | CAlignShotOffsetData.Calculate | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3012–3012](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3012-L3012) | CAlignShotOffsetData.Calculate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 730 | model.ValidateMeasurements | candidate | OverloadResolutionFailure |
| 732 | BuildDesignParameters | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.Common.Recipe.CAlignShotOffsetData.BuildDesignParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION, Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:760 |
| 733 | CShotCoordinatePlanBuilder.BuildDesignShots | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:283 |
| 735 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 736 | new List<ST_ALIGN_SHOT_OFFSET> | resolved | System.Collections.Generic.List<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET>.List(int) |
| 739 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 740 | model.Contains | candidate | OverloadResolutionFailure |
| 741 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 742 | model.Evaluate | candidate | OverloadResolutionFailure |
| 743 | Math.Abs | resolved | double System.Math.Abs(double) |
| 743 | Math.Abs | resolved | double System.Math.Abs(double) |
| 744 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 745 | values.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET>.Add(Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET) |
| 745 | new | resolved | Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET.ST_ALIGN_SHOT_OFFSET(int, int, string, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:699 |
| 745 | RoundValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:706 |
| 745 | RoundValue | resolved | double Drilling.Common.Recipe.CAlignShotOffsetData.RoundValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:706 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 730 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: model.ValidateMeasurements() |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildDesignParameters(recipe, alignKeyMargins) |
| 732 | local-declaration | 지역 변수를 선언합니다: var parameters = BuildDesignParameters(recipe, alignKeyMargins); |
| 732 | variable-initializer | 변수의 초기값을 지정합니다: parameters = BuildDesignParameters(recipe, alignKeyMargins) |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.BuildDesignShots(parameters) |
| 733 | local-declaration | 지역 변수를 선언합니다: var shots = CShotCoordinatePlanBuilder.BuildDesignShots(parameters); |
| 733 | variable-initializer | 변수의 초기값을 지정합니다: shots = CShotCoordinatePlanBuilder.BuildDesignShots(parameters) |
| 734 | if | 조건에 따라 분기합니다: if (shots.Count == 0) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("적용할 Shot이 없습니다.") |
| 735 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("적용할 Shot이 없습니다."); |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_ALIGN_SHOT_OFFSET>(shots.Count) |
| 736 | local-declaration | 지역 변수를 선언합니다: var values = new List<ST_ALIGN_SHOT_OFFSET>(shots.Count); |
| 736 | variable-initializer | 변수의 초기값을 지정합니다: values = new List<ST_ALIGN_SHOT_OFFSET>(shots.Count) |
| 737 | foreach | 컬렉션 요소를 순회합니다: foreach (var shot in shots) |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX) |
| 739 | local-declaration | 지역 변수를 선언합니다: var name = CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX); |
| 739 | variable-initializer | 변수의 초기값을 지정합니다: name = CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: model.Contains(shot.DesignX, shot.DesignY) |
| 740 | if | 조건에 따라 분기합니다: if (!model.Contains(shot.DesignX, shot.DesignY)) |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Cell{shot.CellNo} / {name} (X {shot.DesignX:0.###}, Y {shot.DesignY:0.###})가 선택 키의 보간 범위 밖에 있습니다. 전체 Shot 적용을 취소합니다.") |
| 741 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Cell{shot.CellNo} / {name} (X {shot.DesignX:0.###}, Y {shot.DesignY:0.###})가 선택 키의 보간 범위 밖에 있습니다. 전체 Shot 적용을 취소합니다."); |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: model.Evaluate(shot.DesignX, shot.DesignY) |
| 742 | local-declaration | 지역 변수를 선언합니다: var correction = model.Evaluate(shot.DesignX, shot.DesignY); |
| 742 | variable-initializer | 변수의 초기값을 지정합니다: correction = model.Evaluate(shot.DesignX, shot.DesignY) |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(correction.X) |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(correction.Y) |
| 743 | if | 조건에 따라 분기합니다: if (Math.Abs(correction.X) > MaximumAbsoluteOffset &#124;&#124; Math.Abs(correction.Y) > MaximumAbsoluteOffset) |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Cell{shot.CellNo} / {name}의 계산값이 레시피 Offset 저장 범위를 벗어납니다.") |
| 744 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Cell{shot.CellNo} / {name}의 계산값이 레시피 Offset 저장 범위를 벗어납니다."); |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Add(new(shot.CellNo, shot.CellShotNo, name, shot.DesignX, shot.DesignY, RoundValue(correction.X), RoundValue(correction.Y))) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(shot.CellNo, shot.CellShotNo, name, shot.DesignX, shot.DesignY, RoundValue(correction.X), RoundValue(correction.Y)) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundValue(correction.X) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundValue(correction.Y) |
| 748 | return | 호출자에게 값 또는 제어를 반환합니다: return values; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Calculate"]
 N0["L734 if"]
 M -->|포함| N0
 N1["L737 foreach"]
 M -->|포함| N1
 N2["L740 if"]
 N1 -->|포함| N2
 N3["L743 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ZeroValues` · L751–758

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:751–758](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L751-L758)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET> Drilling.Common.Recipe.CAlignShotOffsetData.ZeroValues(Drilling.Common.Managers.ST_RECIPE_DEFINITION, Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |
| alignKeyMargins | Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3013–3013](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3013-L3013) | CAlignShotOffsetData.ZeroValues | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 756 | BuildDesignParameters | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.Common.Recipe.CAlignShotOffsetData.BuildDesignParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION, Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:760 |
| 757 | CShotCoordinatePlanBuilder.BuildDesignShots(parameters).Select(shot => new ST_ALIGN_SHOT_OFFSET(shot.CellNo, shot.CellShotNo, CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX), shot.DesignX, shot.DesignY, 0, 0)).ToArray | unresolved | None |
| 757 | CShotCoordinatePlanBuilder.BuildDesignShots(parameters).Select | candidate | OverloadResolutionFailure |
| 757 | CShotCoordinatePlanBuilder.BuildDesignShots | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:283 |
| 757 | new ST_ALIGN_SHOT_OFFSET | resolved | Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET.ST_ALIGN_SHOT_OFFSET(int, int, string, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:699 |
| 757 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildDesignParameters(recipe, alignKeyMargins) |
| 756 | local-declaration | 지역 변수를 선언합니다: var parameters = BuildDesignParameters(recipe, alignKeyMargins); |
| 756 | variable-initializer | 변수의 초기값을 지정합니다: parameters = BuildDesignParameters(recipe, alignKeyMargins) |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.BuildDesignShots(parameters).Select(shot => new ST_ALIGN_SHOT_OFFSET(shot.CellNo, shot.CellShotNo, CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX), shot.DesignX, shot.D… |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.BuildDesignShots(parameters).Select(shot => new ST_ALIGN_SHOT_OFFSET(shot.CellNo, shot.CellShotNo, CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX), shot.DesignX, shot.D… |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.BuildDesignShots(parameters) |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_ALIGN_SHOT_OFFSET(shot.CellNo, shot.CellShotNo, CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX), shot.DesignX, shot.DesignY, 0, 0) |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX) |
| 757 | return | 호출자에게 값 또는 제어를 반환합니다: return CShotCoordinatePlanBuilder.BuildDesignShots(parameters).Select(shot => new ST_ALIGN_SHOT_OFFSET(shot.CellNo, shot.CellShotNo, CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX), shot.DesignX, shot.Desi |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildDesignParameters` · L760–771

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:760–771](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L760-L771)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, string> Drilling.Common.Recipe.CAlignShotOffsetData.BuildDesignParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION, Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |
| alignKeyMargins | Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:732–732](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L732-L732) | BuildDesignParameters | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:756–756](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L756-L756) | BuildDesignParameters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 765 | recipe.Parameters .Where(parameter => !IsParameterKey(parameter.Key)) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToDictionary<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 765 | recipe.Parameters .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Where<Drilling.Common.Managers.ST_RECIPE_PARAMETER>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, bool>) |
| 766 | IsParameterKey | resolved | bool Drilling.Common.Recipe.CAlignShotOffsetData.IsParameterKey(string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:704 |
| 768 | alignKeyMargins.X.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 769 | alignKeyMargins.Y.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Parameters .Where(parameter => !IsParameterKey(parameter.Key)) |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Parameters .Where(parameter => !IsParameterKey(parameter.Key)) .ToDictionary(parameter => parameter.Key, parameter => parameter.Value, StringComparer.OrdinalIgnoreCase) |
| 765 | local-declaration | 지역 변수를 선언합니다: var parameters = recipe.Parameters .Where(parameter => !IsParameterKey(parameter.Key)) .ToDictionary(parameter => parameter.Key, parameter => parameter.Value, StringComparer.OrdinalIgnoreCase); |
| 765 | variable-initializer | 변수의 초기값을 지정합니다: parameters = recipe.Parameters .Where(parameter => !IsParameterKey(parameter.Key)) .ToDictionary(parameter => parameter.Key, parameter => parameter.Value, StringComparer.OrdinalIgnoreCase) |
| 766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsParameterKey(parameter.Key) |
| 768 | assignment | 값을 대상에 대입합니다: parameters[CAlignKeyMarginSettings.MarginXKey] = alignKeyMargins.X.ToString("R", CultureInfo.InvariantCulture) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: alignKeyMargins.X.ToString("R", CultureInfo.InvariantCulture) |
| 769 | assignment | 값을 대상에 대입합니다: parameters[CAlignKeyMarginSettings.MarginYKey] = alignKeyMargins.Y.ToString("R", CultureInfo.InvariantCulture) |
| 769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: alignKeyMargins.Y.ToString("R", CultureInfo.InvariantCulture) |
| 770 | return | 호출자에게 값 또는 제어를 반환합니다: return parameters; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L773–816

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:773–816](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L773-L816)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_RECIPE_DEFINITION Drilling.Common.Recipe.CAlignShotOffsetData.Apply(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Managers.ST_RECIPE_DEFINITION |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |
| offsets | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CRecipeManager.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CRecipeManager.cs#L103-L103) | CAlignShotOffsetData.Apply | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3059–3059](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3059-L3059) | CAlignShotOffsetData.Apply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 775 | recipe.Parameters.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToDictionary<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 778 | Add | resolved | void Add(Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET, string, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:786 |
| 779 | Add | resolved | void Add(Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET, string, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:786 |
| 784 | parameters.Values.ToArray | resolved | Drilling.Common.Managers.ST_RECIPE_PARAMETER[] System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToArray<Drilling.Common.Managers.ST_RECIPE_PARAMETER>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Parameters.ToDictionary(parameter => parameter.Key, StringComparer.OrdinalIgnoreCase) |
| 775 | local-declaration | 지역 변수를 선언합니다: var parameters = recipe.Parameters.ToDictionary(parameter => parameter.Key, StringComparer.OrdinalIgnoreCase); |
| 775 | variable-initializer | 변수의 초기값을 지정합니다: parameters = recipe.Parameters.ToDictionary(parameter => parameter.Key, StringComparer.OrdinalIgnoreCase) |
| 776 | foreach | 컬렉션 요소를 순회합니다: foreach (var offset in offsets) |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(offset, "X", offset.X) |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(offset, "Y", offset.Y) |
| 782 | return | 호출자에게 값 또는 제어를 반환합니다: return recipe with { Parameters = parameters.Values.ToArray() }; |
| 784 | assignment | 값을 대상에 대입합니다: Parameters = parameters.Values.ToArray() |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.Values.ToArray() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Apply"]
 N0["L776 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Add` · L786–815

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:786–815](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L786-L815)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Add(Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET, string, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| offset | Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET | None | False /  |
| axis | string | None | False /  |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:778–778](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L778-L778) | Add | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:779–779](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L779-L779) | Add | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 788 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 788 | Math.Abs | resolved | double System.Math.Abs(double) |
| 789 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 790 | ParameterKey | resolved | string Drilling.Common.Recipe.CAlignShotOffsetData.ParameterKey(int, string, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:705 |
| 791 | IsParameterKey | resolved | bool Drilling.Common.Recipe.CAlignShotOffsetData.IsParameterKey(string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:704 |
| 792 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 793 | FormatValue | resolved | string Drilling.Common.Recipe.CAlignShotOffsetData.FormatValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:715 |
| 794 | parameters.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Managers.ST_RECIPE_PARAMETER>.TryGetValue(string, out Drilling.Common.Managers.ST_RECIPE_PARAMETER) |
| 799 | new ST_RECIPE_PARAMETER | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value) |
| 788 | if | 조건에 따라 분기합니다: if (!double.IsFinite(value) &#124;&#124; Math.Abs(value) > MaximumAbsoluteOffset) |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("유효하지 않은 Align Offset입니다.") |
| 789 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("유효하지 않은 Align Offset입니다."); |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParameterKey(offset.CellNo, offset.ShotName, axis) |
| 790 | local-declaration | 지역 변수를 선언합니다: var key = ParameterKey(offset.CellNo, offset.ShotName, axis); |
| 790 | variable-initializer | 변수의 초기값을 지정합니다: key = ParameterKey(offset.CellNo, offset.ShotName, axis) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsParameterKey(key) |
| 791 | if | 조건에 따라 분기합니다: if (!IsParameterKey(key)) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Shot Align Offset 항목을 확인하세요.") |
| 792 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Shot Align Offset 항목을 확인하세요."); |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatValue(value) |
| 793 | local-declaration | 지역 변수를 선언합니다: var text = FormatValue(value); |
| 793 | variable-initializer | 변수의 초기값을 지정합니다: text = FormatValue(value) |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var existing) |
| 794 | assignment | 값을 대상에 대입합니다: parameters[key] = parameters.TryGetValue(key, out var existing) ? existing with { Value = text } : new ST_RECIPE_PARAMETER( $"Shot Group {offset.ShotName} Align Offset {axis}", text, "mm", "-100000 - 100000", "0.000", "CELL", "SHO |
| 794 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameters.TryGetValue(key, out var existing) ? existing with { Value = text } : new ST_RECIPE_PARAMETER( $"Shot Group {offset.ShotName} Align Offset {axis}", text, "mm", "-100000 - 100000", "0.000", "CELL", "SHOT_GROUP", key, "De |
| 796 | assignment | 값을 대상에 대입합니다: Value = text |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_RECIPE_PARAMETER( $"Shot Group {offset.ShotName} Align Offset {axis}", text, "mm", "-100000 - 100000", "0.000", "CELL", "SHOT_GROUP", key, "Design-coordinate align correction; head direction is applied at script g… |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Add"]
 N0["L788 if"]
 M -->|포함| N0
 N1["L791 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RetainUneditedOffsets` · L820–830

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:820–830](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L820-L830)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_RECIPE_DEFINITION Drilling.Common.Recipe.CAlignShotOffsetData.RetainUneditedOffsets(Drilling.Common.Managers.ST_RECIPE_DEFINITION, Drilling.Common.Managers.ST_RECIPE_DEFINITION?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Managers.ST_RECIPE_DEFINITION |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:36489:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| edited | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |
| saved | Drilling.Common.Managers.ST_RECIPE_DEFINITION? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CRecipeManager.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CRecipeManager.cs#L153-L153) | global::Drilling.Common.Recipe.CAlignShotOffsetData.RetainUneditedOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 824 | edited.Parameters.Select(parameter => parameter.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 824 | edited.Parameters.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Select<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>) |
| 825 | saved.Parameters.Where(parameter => IsParameterKey(parameter.Key) && !keys.Contains(parameter.Key)).ToArray | resolved | Drilling.Common.Managers.ST_RECIPE_PARAMETER[] System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToArray<Drilling.Common.Managers.ST_RECIPE_PARAMETER>() |
| 825 | saved.Parameters.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Where<Drilling.Common.Managers.ST_RECIPE_PARAMETER>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, bool>) |
| 825 | IsParameterKey | resolved | bool Drilling.Common.Recipe.CAlignShotOffsetData.IsParameterKey(string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:704 |
| 825 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 828 | edited.Parameters.Concat(retained).ToArray | resolved | Drilling.Common.Managers.ST_RECIPE_PARAMETER[] System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToArray<Drilling.Common.Managers.ST_RECIPE_PARAMETER>() |
| 828 | edited.Parameters.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Concat<Drilling.Common.Managers.ST_RECIPE_PARAMETER>(System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 822 | if | 조건에 따라 분기합니다: if (saved is null) |
| 823 | return | 호출자에게 값 또는 제어를 반환합니다: return edited; |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edited.Parameters.Select(parameter => parameter.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edited.Parameters.Select(parameter => parameter.Key) |
| 824 | local-declaration | 지역 변수를 선언합니다: var keys = edited.Parameters.Select(parameter => parameter.Key).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 824 | variable-initializer | 변수의 초기값을 지정합니다: keys = edited.Parameters.Select(parameter => parameter.Key).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Parameters.Where(parameter => IsParameterKey(parameter.Key) && !keys.Contains(parameter.Key)).ToArray() |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Parameters.Where(parameter => IsParameterKey(parameter.Key) && !keys.Contains(parameter.Key)) |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsParameterKey(parameter.Key) |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(parameter.Key) |
| 825 | local-declaration | 지역 변수를 선언합니다: var retained = saved.Parameters.Where(parameter => IsParameterKey(parameter.Key) && !keys.Contains(parameter.Key)).ToArray(); |
| 825 | variable-initializer | 변수의 초기값을 지정합니다: retained = saved.Parameters.Where(parameter => IsParameterKey(parameter.Key) && !keys.Contains(parameter.Key)).ToArray() |
| 826 | conditional-expression | 조건에 따라 결과식을 선택합니다: retained.Length == 0 ? edited : edited with { Parameters = edited.Parameters.Concat(retained).ToArray() } |
| 826 | return | 호출자에게 값 또는 제어를 반환합니다: return retained.Length == 0 ? edited : edited with { Parameters = edited.Parameters.Concat(retained).ToArray() }; |
| 828 | assignment | 값을 대상에 대입합니다: Parameters = edited.Parameters.Concat(retained).ToArray() |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edited.Parameters.Concat(retained).ToArray() |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edited.Parameters.Concat(retained) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RetainUneditedOffsets"]
 N0["L822 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Empty` · L835–835

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:835–835](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L835-L835)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.Empty |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44001:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 835 | new | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.ST_RECIPE_SHOT_MASKING_RESULT(System.Collections.Generic.IReadOnlyList<int>, System.Collections.Generic.IReadOnlyList<int>, bool, bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:833 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], [], false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Empty` · L835–835

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:835–835](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L835-L835)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.Empty.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44001:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMasked` · L837–843

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:837–843](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L837-L843)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.IsMasked |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44001:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMasked` · L839–842

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:839–842](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L839-L842)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.IsMasked.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44001:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 841 | return | 호출자에게 값 또는 제어를 반환합니다: return BeamNumbers.Count > 0; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShouldSkipLaser` · L845–851

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:845–851](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L845-L851)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.ShouldSkipLaser |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44001:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShouldSkipLaser` · L847–850

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:847–850](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L847-L850)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.ShouldSkipLaser.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44001:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 849 | return | 호출자에게 값 또는 제어를 반환합니다: return IsMasked &#124;&#124; IsChessSkipped; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MaximumCellModelTypeCount` · L856–856

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:856–856](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L856-L856)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.MaximumCellModelTypeCount |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 856 | variable-initializer | 변수의 초기값을 지정합니다: MaximumCellModelTypeCount = 5 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MaximumMaskingHoleCount` · L857–857

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:857–857](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L857-L857)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.MaximumMaskingHoleCount |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 857 | variable-initializer | 변수의 초기값을 지정합니다: MaximumMaskingHoleCount = 3 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Epsilon` · L858–858

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:858–858](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L858-L858)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.Epsilon |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 858 | variable-initializer | 변수의 초기값을 지정합니다: Epsilon = 0.000000001 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_models` · L859–859

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:859–859](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L859-L859)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA> Drilling.Common.Recipe.CRecipeShotMaskingPlan._models |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_modelPatterns` · L860–860

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:860–860](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L860-L860)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA> Drilling.Common.Recipe.CRecipeShotMaskingPlan._modelPatterns |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellModelTypes` · L861–861

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:861–861](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L861-L861)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<int, int> Drilling.Common.Recipe.CRecipeShotMaskingPlan._cellModelTypes |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<int, int> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_modelTypeCount` · L862–862

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:862–862](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L862-L862)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan._modelTypeCount |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_splitBeamCount` · L863–863

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:863–863](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L863-L863)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan._splitBeamCount |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L864–877

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:864–877](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L864-L877)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.CRecipeShotMaskingPlan(System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA>, System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA>, System.Collections.Generic.IReadOnlyDictionary<int, int>, int, int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| models | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA> | None | False /  |
| modelPatterns | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA> | None | False /  |
| cellModelTypes | System.Collections.Generic.IReadOnlyDictionary<int, int> | None | False /  |
| modelTypeCount | int | None | False /  |
| splitBeamCount | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:916–916](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L916-L916) | new CRecipeShotMaskingPlan | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 872 | assignment | 값을 대상에 대입합니다: _models = models |
| 873 | assignment | 값을 대상에 대입합니다: _modelPatterns = modelPatterns |
| 874 | assignment | 값을 대상에 대입합니다: _cellModelTypes = cellModelTypes |
| 875 | assignment | 값을 대상에 대입합니다: _modelTypeCount = modelTypeCount |
| 876 | assignment | 값을 대상에 대입합니다: _splitBeamCount = splitBeamCount |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Build` · L879–917

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:879–917](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L879-L917)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CRecipeShotMaskingPlan Drilling.Common.Recipe.CRecipeShotMaskingPlan.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Recipe.CRecipeShotMaskingPlan |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L106-L106) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.Common/Review/CAutoFineReviewCoordinator.cs:230–230](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L230-L230) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.Common/Review/CReviewManager.cs:602–602](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L602-L602) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L31-L31) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.Common/Station/CStationProcess.cs:1633–1633](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1633-L1633) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L60-L60) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L238-L238) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:583–583](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L583-L583) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs:347–347](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L347-L347) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:881–881](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L881-L881) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:5922–5922](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L5922-L5922) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6406–6406](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6406-L6406) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8163–8163](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8163-L8163) | CRecipeShotMaskingPlan.Build | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3967–3967](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3967-L3967) | CRecipeShotMaskingPlan.Build | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/Program.cs#L110-L110) | CRecipeShotMaskingPlan.Build | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 881 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 882 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 882 | ReadInt | resolved | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1048 |
| 883 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 884 | ReadInt | resolved | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1048 |
| 885 | new Dictionary<int, ST_MODEL_MASKING_AREA> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA>.Dictionary() |
| 886 | new Dictionary<int, ST_MODEL_PATTERN_AREA> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA>.Dictionary() |
| 889 | CRecipeModelPixelCountReader.ReadPatternForModel | resolved | Drilling.Common.Recipe.ST_RECIPE_MODEL_PATTERN Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadPatternForModel(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:455 |
| 892 | new ST_MODEL_PATTERN_AREA | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA.ST_MODEL_PATTERN_AREA(int, int, double, int, int, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1105 |
| 896 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 897 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 900 | Math.Max | resolved | int System.Math.Max(int, int) |
| 902 | BuildModel | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA Drilling.Common.Recipe.CRecipeShotMaskingPlan.BuildModel(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1000 |
| 909 | Math.Max | resolved | int System.Math.Max(int, int) |
| 909 | ReadInt | resolved | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1048 |
| 910 | new Dictionary<int, int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary(int) |
| 913 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 913 | ReadInt | resolved | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1048 |
| 916 | new CRecipeShotMaskingPlan | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.CRecipeShotMaskingPlan(System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA>, System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA>, System.Collections.Generic.IReadOnlyDictionary<int, int>, int, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:864 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 881 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(parameters) |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(ReadInt(parameters, 1, "CELL_MODEL_TYPE_COUNT"), 1, MaximumCellModelTypeCount) |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, 1, "CELL_MODEL_TYPE_COUNT") |
| 882 | local-declaration | 지역 변수를 선언합니다: var modelTypeCount = Math.Clamp(ReadInt(parameters, 1, "CELL_MODEL_TYPE_COUNT"), 1, MaximumCellModelTypeCount); |
| 882 | variable-initializer | 변수의 초기값을 지정합니다: modelTypeCount = Math.Clamp(ReadInt(parameters, 1, "CELL_MODEL_TYPE_COUNT"), 1, MaximumCellModelTypeCount) |
| 883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.09, "PIXEL_SIZE") |
| 883 | local-declaration | 지역 변수를 선언합니다: var pixelSize = ReadDouble(parameters, 0.09, "PIXEL_SIZE"); |
| 883 | variable-initializer | 변수의 초기값을 지정합니다: pixelSize = ReadDouble(parameters, 0.09, "PIXEL_SIZE") |
| 884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, 1, "SPLITED_BEAM_COUNT") |
| 884 | local-declaration | 지역 변수를 선언합니다: var splitBeamCount = ReadInt(parameters, 1, "SPLITED_BEAM_COUNT"); |
| 884 | variable-initializer | 변수의 초기값을 지정합니다: splitBeamCount = ReadInt(parameters, 1, "SPLITED_BEAM_COUNT") |
| 885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, ST_MODEL_MASKING_AREA>() |
| 885 | local-declaration | 지역 변수를 선언합니다: var models = new Dictionary<int, ST_MODEL_MASKING_AREA>(); |
| 885 | variable-initializer | 변수의 초기값을 지정합니다: models = new Dictionary<int, ST_MODEL_MASKING_AREA>() |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, ST_MODEL_PATTERN_AREA>() |
| 886 | local-declaration | 지역 변수를 선언합니다: var modelPatterns = new Dictionary<int, ST_MODEL_PATTERN_AREA>(); |
| 886 | variable-initializer | 변수의 초기값을 지정합니다: modelPatterns = new Dictionary<int, ST_MODEL_PATTERN_AREA>() |
| 887 | variable-initializer | 변수의 초기값을 지정합니다: modelType = 1 |
| 887 | for | 초기화·조건·증감이 있는 반복입니다: for (var modelType = 1; modelType <= modelTypeCount; modelType++) |
| 889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadPatternForModel(parameters, modelType) |
| 889 | local-declaration | 지역 변수를 선언합니다: var modelPattern = CRecipeModelPixelCountReader.ReadPatternForModel(parameters, modelType); |
| 889 | variable-initializer | 변수의 초기값을 지정합니다: modelPattern = CRecipeModelPixelCountReader.ReadPatternForModel(parameters, modelType) |
| 890 | local-declaration | 지역 변수를 선언합니다: var groupPitchMillimeters = pixelSize * modelPattern.ProcessPitch; |
| 890 | variable-initializer | 변수의 초기값을 지정합니다: groupPitchMillimeters = pixelSize * modelPattern.ProcessPitch |
| 891 | conditional-expression | 조건에 따라 결과식을 선택합니다: splitBeamCount <= 0 ? 0.0 : groupPitchMillimeters / splitBeamCount |
| 891 | local-declaration | 지역 변수를 선언합니다: var beamPitchMillimeters = splitBeamCount <= 0 ? 0.0 : groupPitchMillimeters / splitBeamCount; |
| 891 | variable-initializer | 변수의 초기값을 지정합니다: beamPitchMillimeters = splitBeamCount <= 0 ? 0.0 : groupPitchMillimeters / splitBeamCount |
| 892 | assignment | 값을 대상에 대입합니다: modelPatterns[modelType] = new ST_MODEL_PATTERN_AREA( modelPattern.PixelCountX, modelPattern.PixelCountY, pixelSize, Math.Clamp(modelPattern.Chess, 1, 4), Math.Clamp(modelPattern.ChessType, 0, 1), groupPitchMillimeters, beamPitchM |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MODEL_PATTERN_AREA( modelPattern.PixelCountX, modelPattern.PixelCountY, pixelSize, Math.Clamp(modelPattern.Chess, 1, 4), Math.Clamp(modelPattern.ChessType, 0, 1), groupPitchMillimeters, beamPitchMillimeters, beamP… |
| 896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(modelPattern.Chess, 1, 4) |
| 897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(modelPattern.ChessType, 0, 1) |
| 900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, splitBeamCount) |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildModel(parameters, modelType) |
| 902 | local-declaration | 지역 변수를 선언합니다: var model = BuildModel(parameters, modelType); |
| 902 | variable-initializer | 변수의 초기값을 지정합니다: model = BuildModel(parameters, modelType) |
| 903 | if | 조건에 따라 분기합니다: if (model.HasMasking) |
| 905 | assignment | 값을 대상에 대입합니다: models[modelType] = model |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(CCellPatternCalculator.MinCellCount, ReadInt(parameters, CCellPatternCalculator.MinCellCount, "MAX_CELL_NUMBER")) |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, CCellPatternCalculator.MinCellCount, "MAX_CELL_NUMBER") |
| 909 | local-declaration | 지역 변수를 선언합니다: var cellCount = Math.Max(CCellPatternCalculator.MinCellCount, ReadInt(parameters, CCellPatternCalculator.MinCellCount, "MAX_CELL_NUMBER")); |
| 909 | variable-initializer | 변수의 초기값을 지정합니다: cellCount = Math.Max(CCellPatternCalculator.MinCellCount, ReadInt(parameters, CCellPatternCalculator.MinCellCount, "MAX_CELL_NUMBER")) |
| 910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, int>(cellCount) |
| 910 | local-declaration | 지역 변수를 선언합니다: var cellModelTypes = new Dictionary<int, int>(cellCount); |
| 910 | variable-initializer | 변수의 초기값을 지정합니다: cellModelTypes = new Dictionary<int, int>(cellCount) |
| 911 | variable-initializer | 변수의 초기값을 지정합니다: cellNo = 1 |
| 911 | for | 초기화·조건·증감이 있는 반복입니다: for (var cellNo = 1; cellNo <= cellCount; cellNo++) |
| 913 | assignment | 값을 대상에 대입합니다: cellModelTypes[cellNo] = Math.Clamp(ReadInt(parameters, 1, $"CELL{cellNo}_MODEL_TYPE"), 1, modelTypeCount) |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(ReadInt(parameters, 1, $"CELL{cellNo}_MODEL_TYPE"), 1, modelTypeCount) |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, 1, $"CELL{cellNo}_MODEL_TYPE") |
| 916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRecipeShotMaskingPlan(models, modelPatterns, cellModelTypes, modelTypeCount, splitBeamCount) |
| 916 | return | 호출자에게 값 또는 제어를 반환합니다: return new CRecipeShotMaskingPlan(models, modelPatterns, cellModelTypes, modelTypeCount, splitBeamCount); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Build"]
 N0["L887 for"]
 M -->|포함| N0
 N1["L903 if"]
 N0 -->|포함| N1
 N2["L911 for"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EvaluateShot` · L919–920

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:919–920](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L919-L920)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.EvaluateShot(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CAutoFineReviewCoordinator.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L234-L234) | masking.EvaluateShot | False |
| [Drilling.Common/Review/CReviewManager.cs:606–606](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L606-L606) | maskingPlan.EvaluateShot | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L72-L72) | _mask.EvaluateShot | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L73-L73) | _mask.EvaluateShot | False |
| [Drilling.Common/Station/CStationProcess.cs:1634–1634](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1634-L1634) | shotMaskingPlan.EvaluateShot | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L69-L69) | shotMaskingPlan.EvaluateShot | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:377–377](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L377-L377) | maskingPlan.EvaluateShot | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:614–614](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L614-L614) | maskingPlan.EvaluateShot | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L361-L361) | maskingPlan.EvaluateShot | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:884–884](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L884-L884) | maskingPlan.EvaluateShot | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:5962–5962](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L5962-L5962) | _maskingPlan.EvaluateShot | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6416–6416](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6416-L6416) | masking.EvaluateShot | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8168–8168](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8168-L8168) | masking.EvaluateShot | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3970–3970](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3970-L3970) | shotMaskingPlan.EvaluateShot | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/Program.cs#L130-L130) | masking.EvaluateShot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 920 | Evaluate | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.Evaluate(int, int, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:925 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Evaluate(point.CellNo, point.GroupColumn, point.GroupRow) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EvaluateDesignShot` · L922–923

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:922–923](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L922-L923)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.EvaluateDesignShot(Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT) |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L106-L106) | (masking ??= CRecipeShotMaskingPlan.Build(parameters)).EvaluateDesignShot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 923 | Evaluate | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.Evaluate(int, int, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:925 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Evaluate(point.CellNo, point.GroupColumn, point.GroupRow) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Evaluate` · L925–982

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:925–982](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L925-L982)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.Evaluate(int, int, int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cellNo | int | None | False /  |
| columnNo | int | None | False /  |
| rowNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:920–920](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L920-L920) | Evaluate | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:923–923](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L923-L923) | Evaluate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 927 | GetModelType | resolved | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.GetModelType(int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:984 |
| 928 | _modelPatterns.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA>.TryGetValue(int, out Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA) |
| 928 | new ST_MODEL_PATTERN_AREA | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA.ST_MODEL_PATTERN_AREA(int, int, double, int, int, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1105 |
| 929 | IsChessSkipped | resolved | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.IsChessSkipped(int, int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:989 |
| 930 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 930 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 932 | new ST_RECIPE_SHOT_MASKING_RESULT | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.ST_RECIPE_SHOT_MASKING_RESULT(System.Collections.Generic.IReadOnlyList<int>, System.Collections.Generic.IReadOnlyList<int>, bool, bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:833 |
| 935 | _models.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA>.TryGetValue(int, out Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA) |
| 937 | new ST_RECIPE_SHOT_MASKING_RESULT | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.ST_RECIPE_SHOT_MASKING_RESULT(System.Collections.Generic.IReadOnlyList<int>, System.Collections.Generic.IReadOnlyList<int>, bool, bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:833 |
| 940 | .Create | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_CORNER_MASKING_AREA? Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA.Create(int, int, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1154 |
| 941 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 942 | new SortedSet<int> | resolved | System.Collections.Generic.SortedSet<int>.SortedSet() |
| 956 | ST_MASKING_RECT.FromCenter | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.FromCenter(double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1128 |
| 960 | hole.Intersects | resolved | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_HOLE_AREA.Intersects(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1146 |
| 965 | maskedHoleNumbers.Add | resolved | bool System.Collections.Generic.SortedSet<int>.Add(int) |
| 970 | edgeArea.Touches | resolved | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_CORNER_MASKING_AREA.Touches(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1099 |
| 976 | maskedBeamNumbers.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |
| 981 | new ST_RECIPE_SHOT_MASKING_RESULT | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT.ST_RECIPE_SHOT_MASKING_RESULT(System.Collections.Generic.IReadOnlyList<int>, System.Collections.Generic.IReadOnlyList<int>, bool, bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:833 |
| 981 | maskedHoleNumbers.ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetModelType(cellNo) |
| 927 | local-declaration | 지역 변수를 선언합니다: var modelType = GetModelType(cellNo); |
| 927 | variable-initializer | 변수의 초기값을 지정합니다: modelType = GetModelType(cellNo) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _modelPatterns.TryGetValue(modelType, out var pattern) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MODEL_PATTERN_AREA(0, 0, 0.0, 1, 1, 0.0, 0.0, 0.0) |
| 928 | conditional-expression | 조건에 따라 결과식을 선택합니다: _modelPatterns.TryGetValue(modelType, out var pattern) ? pattern : new ST_MODEL_PATTERN_AREA(0, 0, 0.0, 1, 1, 0.0, 0.0, 0.0) |
| 928 | local-declaration | 지역 변수를 선언합니다: var modelPattern = _modelPatterns.TryGetValue(modelType, out var pattern) ? pattern : new ST_MODEL_PATTERN_AREA(0, 0, 0.0, 1, 1, 0.0, 0.0, 0.0); |
| 928 | variable-initializer | 변수의 초기값을 지정합니다: modelPattern = _modelPatterns.TryGetValue(modelType, out var pattern) ? pattern : new ST_MODEL_PATTERN_AREA(0, 0, 0.0, 1, 1, 0.0, 0.0, 0.0) |
| 929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsChessSkipped(columnNo, rowNo, modelPattern) |
| 929 | local-declaration | 지역 변수를 선언합니다: var isChessSkipped = IsChessSkipped(columnNo, rowNo, modelPattern); |
| 929 | variable-initializer | 변수의 초기값을 지정합니다: isChessSkipped = IsChessSkipped(columnNo, rowNo, modelPattern) |
| 930 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(modelPattern.BeamPitchMillimeters) |
| 930 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(modelPattern.GroupPitchMillimeters) |
| 930 | if | 조건에 따라 분기합니다: if (_splitBeamCount <= 0 &#124;&#124; !double.IsFinite(modelPattern.BeamPitchMillimeters) &#124;&#124; modelPattern.BeamPitchMillimeters <= 0.0 &#124;&#124; !double.IsFinite(modelPattern.GroupPitchMillimeters)) |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_RECIPE_SHOT_MASKING_RESULT([], [], false, true) |
| 932 | conditional-expression | 조건에 따라 결과식을 선택합니다: isChessSkipped ? new ST_RECIPE_SHOT_MASKING_RESULT([], [], false, true) : ST_RECIPE_SHOT_MASKING_RESULT.Empty |
| 932 | return | 호출자에게 값 또는 제어를 반환합니다: return isChessSkipped ? new ST_RECIPE_SHOT_MASKING_RESULT([], [], false, true) : ST_RECIPE_SHOT_MASKING_RESULT.Empty; |
| 935 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _models.TryGetValue(modelType, out var model) |
| 935 | if | 조건에 따라 분기합니다: if (!_models.TryGetValue(modelType, out var model)) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_RECIPE_SHOT_MASKING_RESULT([], [], false, true) |
| 937 | conditional-expression | 조건에 따라 결과식을 선택합니다: isChessSkipped ? new ST_RECIPE_SHOT_MASKING_RESULT([], [], false, true) : ST_RECIPE_SHOT_MASKING_RESULT.Empty |
| 937 | return | 호출자에게 값 또는 제어를 반환합니다: return isChessSkipped ? new ST_RECIPE_SHOT_MASKING_RESULT([], [], false, true) : ST_RECIPE_SHOT_MASKING_RESULT.Empty; |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Create(modelPattern.PixelCountX, modelPattern.PixelCountY, modelPattern.PixelSizeMillimeters, modelPattern.BeamHalfSpanMillimeters) |
| 940 | local-declaration | 지역 변수를 선언합니다: var edgeArea = model.Edge?.Create(modelPattern.PixelCountX, modelPattern.PixelCountY, modelPattern.PixelSizeMillimeters, modelPattern.BeamHalfSpanMillimeters); |
| 940 | variable-initializer | 변수의 초기값을 지정합니다: edgeArea = model.Edge?.Create(modelPattern.PixelCountX, modelPattern.PixelCountY, modelPattern.PixelSizeMillimeters, modelPattern.BeamHalfSpanMillimeters) |
| 941 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 941 | local-declaration | 지역 변수를 선언합니다: var maskedBeamNumbers = new List<int>(); |
| 941 | variable-initializer | 변수의 초기값을 지정합니다: maskedBeamNumbers = new List<int>() |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SortedSet<int>() |
| 942 | local-declaration | 지역 변수를 선언합니다: var maskedHoleNumbers = new SortedSet<int>(); |
| 942 | variable-initializer | 변수의 초기값을 지정합니다: maskedHoleNumbers = new SortedSet<int>() |
| 943 | local-declaration | 지역 변수를 선언합니다: var isEdgeMasked = false; |
| 943 | variable-initializer | 변수의 초기값을 지정합니다: isEdgeMasked = false |
| 944 | local-declaration | 지역 변수를 선언합니다: var beamHalfSpan = modelPattern.BeamPitchMillimeters / 2.0; |
| 944 | variable-initializer | 변수의 초기값을 지정합니다: beamHalfSpan = modelPattern.BeamPitchMillimeters / 2.0 |
| 945 | local-declaration | 지역 변수를 선언합니다: var centerIndex = (_splitBeamCount - 1) / 2.0; |
| 945 | variable-initializer | 변수의 초기값을 지정합니다: centerIndex = (_splitBeamCount - 1) / 2.0 |
| 950 | local-declaration | 지역 변수를 선언합니다: var centerX = columnNo * modelPattern.GroupPitchMillimeters; |
| 950 | variable-initializer | 변수의 초기값을 지정합니다: centerX = columnNo * modelPattern.GroupPitchMillimeters |
| 951 | local-declaration | 지역 변수를 선언합니다: var centerY = rowNo * modelPattern.GroupPitchMillimeters; |
| 951 | variable-initializer | 변수의 초기값을 지정합니다: centerY = rowNo * modelPattern.GroupPitchMillimeters |
| 952 | variable-initializer | 변수의 초기값을 지정합니다: row = 0 |
| 952 | for | 초기화·조건·증감이 있는 반복입니다: for (var row = 0; row < _splitBeamCount; row++) |
| 954 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 954 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < _splitBeamCount; column++) |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_MASKING_RECT.FromCenter(centerX + ((column - centerIndex) * modelPattern.BeamPitchMillimeters), centerY + ((row - centerIndex) * modelPattern.BeamPitchMillimeters), beamHalfSpan) |
| 956 | local-declaration | 지역 변수를 선언합니다: var beamBounds = ST_MASKING_RECT.FromCenter(centerX + ((column - centerIndex) * modelPattern.BeamPitchMillimeters), centerY + ((row - centerIndex) * modelPattern.BeamPitchMillimeters), beamHalfSpan); |
| 956 | variable-initializer | 변수의 초기값을 지정합니다: beamBounds = ST_MASKING_RECT.FromCenter(centerX + ((column - centerIndex) * modelPattern.BeamPitchMillimeters), centerY + ((row - centerIndex) * modelPattern.BeamPitchMillimeters), beamHalfSpan) |
| 957 | local-declaration | 지역 변수를 선언합니다: var isHoleMasked = false; |
| 957 | variable-initializer | 변수의 초기값을 지정합니다: isHoleMasked = false |
| 958 | foreach | 컬렉션 요소를 순회합니다: foreach (var hole in model.Holes) |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hole.Intersects(beamBounds) |
| 960 | if | 조건에 따라 분기합니다: if (!hole.Intersects(beamBounds)) |
| 962 | continue | 다음 반복으로 진행합니다: continue; |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maskedHoleNumbers.Add(hole.HoleNo) |
| 966 | assignment | 값을 대상에 대입합니다: isHoleMasked = true |
| 967 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 970 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edgeArea.Touches(beamBounds) |
| 970 | local-declaration | 지역 변수를 선언합니다: var isOutsideEdge = edgeArea is not null && edgeArea.Touches(beamBounds); |
| 970 | variable-initializer | 변수의 초기값을 지정합니다: isOutsideEdge = edgeArea is not null && edgeArea.Touches(beamBounds) |
| 971 | if | 조건에 따라 분기합니다: if (!isHoleMasked && !isOutsideEdge) |
| 973 | continue | 다음 반복으로 진행합니다: continue; |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maskedBeamNumbers.Add((row * _splitBeamCount) + column + 1) |
| 977 | assignment | 값을 대상에 대입합니다: isEdgeMasked = isEdgeMasked &#124;&#124; isOutsideEdge |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_RECIPE_SHOT_MASKING_RESULT(maskedBeamNumbers, maskedHoleNumbers.ToArray(), isEdgeMasked, isChessSkipped) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maskedHoleNumbers.ToArray() |
| 981 | conditional-expression | 조건에 따라 결과식을 선택합니다: maskedBeamNumbers.Count == 0 && !isChessSkipped ? ST_RECIPE_SHOT_MASKING_RESULT.Empty : new ST_RECIPE_SHOT_MASKING_RESULT(maskedBeamNumbers, maskedHoleNumbers.ToArray(), isEdgeMasked, isChessSkipped) |
| 981 | return | 호출자에게 값 또는 제어를 반환합니다: return maskedBeamNumbers.Count == 0 && !isChessSkipped ? ST_RECIPE_SHOT_MASKING_RESULT.Empty : new ST_RECIPE_SHOT_MASKING_RESULT(maskedBeamNumbers, maskedHoleNumbers.ToArray(), isEdgeMasked, isChessSkipped); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Evaluate"]
 N0["L930 if"]
 M -->|포함| N0
 N1["L935 if"]
 M -->|포함| N1
 N2["L952 for"]
 M -->|포함| N2
 N3["L954 for"]
 N2 -->|포함| N3
 N4["L958 foreach"]
 N3 -->|포함| N4
 N5["L960 if"]
 N4 -->|포함| N5
 N6["L971 if"]
 N3 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetModelType` · L984–987

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:984–987](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L984-L987)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.GetModelType(int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cellNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:927–927](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L927-L927) | GetModelType | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 986 | _cellModelTypes.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<int, int>.TryGetValue(int, out int) |
| 986 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellModelTypes.TryGetValue(cellNo, out var cellModelType) |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(cellModelType, 1, _modelTypeCount) |
| 986 | conditional-expression | 조건에 따라 결과식을 선택합니다: _cellModelTypes.TryGetValue(cellNo, out var cellModelType) ? Math.Clamp(cellModelType, 1, _modelTypeCount) : 1 |
| 986 | return | 호출자에게 값 또는 제어를 반환합니다: return _cellModelTypes.TryGetValue(cellNo, out var cellModelType) ? Math.Clamp(cellModelType, 1, _modelTypeCount) : 1; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsChessSkipped` · L989–998

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:989–998](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L989-L998)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.IsChessSkipped(int, int, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| columnNo | int | None | False /  |
| rowNo | int | None | False /  |
| modelPattern | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_PATTERN_AREA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:929–929](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L929-L929) | IsChessSkipped | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 997 | PositiveModulo | resolved | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.PositiveModulo(int, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1084 |
| 997 | PositiveModulo | resolved | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.PositiveModulo(int, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1084 |
| 997 | PositiveModulo | resolved | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.PositiveModulo(int, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1084 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 992 | if | 조건에 따라 분기합니다: if (modelPattern.Chess <= 1) |
| 994 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositiveModulo(columnNo, modelPattern.Chess) |
| 997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositiveModulo(rowNo, modelPattern.Chess) |
| 997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositiveModulo(columnNo - rowNo, modelPattern.Chess) |
| 997 | conditional-expression | 조건에 따라 결과식을 선택합니다: modelPattern.ChessType == 0 ? PositiveModulo(columnNo, modelPattern.Chess) != 0 &#124;&#124; PositiveModulo(rowNo, modelPattern.Chess) != 0 : PositiveModulo(columnNo - rowNo, modelPattern.Chess) != 0 |
| 997 | return | 호출자에게 값 또는 제어를 반환합니다: return modelPattern.ChessType == 0 ? PositiveModulo(columnNo, modelPattern.Chess) != 0 &#124;&#124; PositiveModulo(rowNo, modelPattern.Chess) != 0 : PositiveModulo(columnNo - rowNo, modelPattern.Chess) != 0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsChessSkipped"]
 N0["L992 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildModel` · L1000–1020

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1000–1020](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1000-L1020)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA Drilling.Common.Recipe.CRecipeShotMaskingPlan.BuildModel(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| modelType | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:902–902](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L902-L902) | BuildModel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1002 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 1003 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 1003 | ReadInt | resolved | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1048 |
| 1004 | new List<ST_MASKING_HOLE_AREA> | resolved | System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_HOLE_AREA>.List(int) |
| 1007 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1008 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1009 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1010 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1011 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1011 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1011 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1011 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1016 | holes.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_HOLE_AREA>.Add(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_HOLE_AREA) |
| 1016 | new ST_MASKING_HOLE_AREA | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_HOLE_AREA.ST_MASKING_HOLE_AREA(int, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1144 |
| 1019 | new ST_MODEL_MASKING_AREA | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA.ST_MODEL_MASKING_AREA(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_HOLE_AREA>, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA?) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1115 |
| 1019 | BuildEdge | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA? Drilling.Common.Recipe.CRecipeShotMaskingPlan.BuildEdge(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1022 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1002 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(modelType, 1, MaximumCellModelTypeCount) |
| 1002 | local-declaration | 지역 변수를 선언합니다: var prefix = $"MODEL{Math.Clamp(modelType, 1, MaximumCellModelTypeCount)}_"; |
| 1002 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"MODEL{Math.Clamp(modelType, 1, MaximumCellModelTypeCount)}_" |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(ReadInt(parameters, 0, $"{prefix}MASKING_HOLE_NUMBER"), 0, MaximumMaskingHoleCount) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, 0, $"{prefix}MASKING_HOLE_NUMBER") |
| 1003 | local-declaration | 지역 변수를 선언합니다: var holeCount = Math.Clamp(ReadInt(parameters, 0, $"{prefix}MASKING_HOLE_NUMBER"), 0, MaximumMaskingHoleCount); |
| 1003 | variable-initializer | 변수의 초기값을 지정합니다: holeCount = Math.Clamp(ReadInt(parameters, 0, $"{prefix}MASKING_HOLE_NUMBER"), 0, MaximumMaskingHoleCount) |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_MASKING_HOLE_AREA>(holeCount) |
| 1004 | local-declaration | 지역 변수를 선언합니다: var holes = new List<ST_MASKING_HOLE_AREA>(holeCount); |
| 1004 | variable-initializer | 변수의 초기값을 지정합니다: holes = new List<ST_MASKING_HOLE_AREA>(holeCount) |
| 1005 | variable-initializer | 변수의 초기값을 지정합니다: holeNo = 1 |
| 1005 | for | 초기화·조건·증감이 있는 반복입니다: for (var holeNo = 1; holeNo <= holeCount; holeNo++) |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, double.NaN, $"{prefix}MASKING_HOLE{holeNo}_X") |
| 1007 | local-declaration | 지역 변수를 선언합니다: var x = ReadDouble(parameters, double.NaN, $"{prefix}MASKING_HOLE{holeNo}_X"); |
| 1007 | variable-initializer | 변수의 초기값을 지정합니다: x = ReadDouble(parameters, double.NaN, $"{prefix}MASKING_HOLE{holeNo}_X") |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, double.NaN, $"{prefix}MASKING_HOLE{holeNo}_Y") |
| 1008 | local-declaration | 지역 변수를 선언합니다: var y = ReadDouble(parameters, double.NaN, $"{prefix}MASKING_HOLE{holeNo}_Y"); |
| 1008 | variable-initializer | 변수의 초기값을 지정합니다: y = ReadDouble(parameters, double.NaN, $"{prefix}MASKING_HOLE{holeNo}_Y") |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"{prefix}MASKING_HOLE{holeNo}_SIZE_X") |
| 1009 | local-declaration | 지역 변수를 선언합니다: var sizeX = ReadDouble(parameters, 0.0, $"{prefix}MASKING_HOLE{holeNo}_SIZE_X"); |
| 1009 | variable-initializer | 변수의 초기값을 지정합니다: sizeX = ReadDouble(parameters, 0.0, $"{prefix}MASKING_HOLE{holeNo}_SIZE_X") |
| 1010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"{prefix}MASKING_HOLE{holeNo}_SIZE_Y") |
| 1010 | local-declaration | 지역 변수를 선언합니다: var sizeY = ReadDouble(parameters, 0.0, $"{prefix}MASKING_HOLE{holeNo}_SIZE_Y"); |
| 1010 | variable-initializer | 변수의 초기값을 지정합니다: sizeY = ReadDouble(parameters, 0.0, $"{prefix}MASKING_HOLE{holeNo}_SIZE_Y") |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(sizeX) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(sizeY) |
| 1011 | if | 조건에 따라 분기합니다: if (!double.IsFinite(x) &#124;&#124; !double.IsFinite(y) &#124;&#124; !double.IsFinite(sizeX) &#124;&#124; !double.IsFinite(sizeY) &#124;&#124; sizeX <= 0.0 &#124;&#124; sizeY <= 0.0) |
| 1013 | continue | 다음 반복으로 진행합니다: continue; |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: holes.Add(new ST_MASKING_HOLE_AREA(holeNo, x, y, sizeX, sizeY)) |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MASKING_HOLE_AREA(holeNo, x, y, sizeX, sizeY) |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MODEL_MASKING_AREA(holes, BuildEdge(parameters, prefix)) |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEdge(parameters, prefix) |
| 1019 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MODEL_MASKING_AREA(holes, BuildEdge(parameters, prefix)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildModel"]
 N0["L1005 for"]
 M -->|포함| N0
 N1["L1011 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildEdge` · L1022–1046

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1022–1046](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1022-L1046)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA? Drilling.Common.Recipe.CRecipeShotMaskingPlan.BuildEdge(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA? |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| prefix | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1019–1019](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1019-L1019) | BuildEdge | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1025 | ST_MASKING_POINT.FromPositiveOffset | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT.FromPositiveOffset(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1091 |
| 1025 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1025 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1026 | ST_MASKING_POINT.FromPositiveOffset | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT.FromPositiveOffset(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1091 |
| 1026 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1026 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1027 | ST_MASKING_POINT.FromPositiveOffset | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT.FromPositiveOffset(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1091 |
| 1027 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1027 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1028 | ST_MASKING_POINT.FromPositiveOffset | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT.FromPositiveOffset(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1091 |
| 1028 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1028 | ReadDouble | resolved | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071 |
| 1040 | values.All | resolved | bool System.Collections.Generic.IEnumerable<double>.All<double>(System.Func<double, bool>) |
| 1040 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1045 | values.Any | resolved | bool System.Collections.Generic.IEnumerable<double>.Any<double>(System.Func<double, bool>) |
| 1045 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1045 | new ST_EDGE_MASKING_AREA | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA.ST_EDGE_MASKING_AREA(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT, Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1152 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1024 | local-declaration | 지역 변수를 선언합니다: const double tolerance = 0.001; |
| 1024 | variable-initializer | 변수의 초기값을 지정합니다: tolerance = 0.001 |
| 1025 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_LEFT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_LEFT_ROUND_Y")) |
| 1025 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_LEFT_ROUND_X") |
| 1025 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_LEFT_ROUND_Y") |
| 1025 | local-declaration | 지역 변수를 선언합니다: var upLeft = ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_LEFT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_LEFT_ROUND_Y")); |
| 1025 | variable-initializer | 변수의 초기값을 지정합니다: upLeft = ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_LEFT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_LEFT_ROUND_Y")) |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_RIGHT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_RIGHT_ROUND_Y")) |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_RIGHT_ROUND_X") |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_RIGHT_ROUND_Y") |
| 1026 | local-declaration | 지역 변수를 선언합니다: var upRight = ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_RIGHT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_RIGHT_ROUND_Y")); |
| 1026 | variable-initializer | 변수의 초기값을 지정합니다: upRight = ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_RIGHT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_UP_RIGHT_ROUND_Y")) |
| 1027 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_LEFT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_LEFT_ROUND_Y")) |
| 1027 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_LEFT_ROUND_X") |
| 1027 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_LEFT_ROUND_Y") |
| 1027 | local-declaration | 지역 변수를 선언합니다: var downLeft = ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_LEFT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_LEFT_ROUND_Y")); |
| 1027 | variable-initializer | 변수의 초기값을 지정합니다: downLeft = ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_LEFT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_LEFT_ROUND_Y")) |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_RIGHT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_RIGHT_ROUND_Y")) |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_RIGHT_ROUND_X") |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_RIGHT_ROUND_Y") |
| 1028 | local-declaration | 지역 변수를 선언합니다: var downRight = ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_RIGHT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_RIGHT_ROUND_Y")); |
| 1028 | variable-initializer | 변수의 초기값을 지정합니다: downRight = ST_MASKING_POINT.FromPositiveOffset(ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_RIGHT_ROUND_X"), ReadDouble(parameters, 0.0, $"{prefix}CELL_DOWN_RIGHT_ROUND_Y")) |
| 1029 | local-declaration | 지역 변수를 선언합니다: var values = new[] { upLeft.X, upLeft.Y, upRight.X, upRight.Y, downLeft.X, downLeft.Y, downRight.X, downRight.Y }; |
| 1029 | variable-initializer | 변수의 초기값을 지정합니다: values = new[] { upLeft.X, upLeft.Y, upRight.X, upRight.Y, downLeft.X, downLeft.Y, downRight.X, downRight.Y } |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.All(value => Math.Abs(value) <= tolerance) |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value) |
| 1040 | if | 조건에 따라 분기합니다: if (values.All(value => Math.Abs(value) <= tolerance)) |
| 1042 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1045 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Any(value => !double.IsFinite(value)) |
| 1045 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1045 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_EDGE_MASKING_AREA(upLeft, upRight, downLeft, downRight) |
| 1045 | conditional-expression | 조건에 따라 결과식을 선택합니다: values.Any(value => !double.IsFinite(value)) ? null : new ST_EDGE_MASKING_AREA(upLeft, upRight, downLeft, downRight) |
| 1045 | return | 호출자에게 값 또는 제어를 반환합니다: return values.Any(value => !double.IsFinite(value)) ? null : new ST_EDGE_MASKING_AREA(upLeft, upRight, downLeft, downRight); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildEdge"]
 N0["L1040 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadInt` · L1048–1069

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1048–1069](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1048-L1069)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | int | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:882–882](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L882-L882) | ReadInt | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:884–884](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L884-L884) | ReadInt | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:909–909](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L909-L909) | ReadInt | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:913–913](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L913-L913) | ReadInt | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1003–1003](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1003-L1003) | ReadInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1052 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1057 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1062 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1064 | Math.Round | resolved | double System.Math.Round(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1050 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys) |
| 1052 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 1052 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(key, out var value)) |
| 1054 | continue | 다음 반복으로 진행합니다: continue; |
| 1057 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var intResult) |
| 1057 | if | 조건에 따라 분기합니다: if (int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var intResult)) |
| 1059 | return | 호출자에게 값 또는 제어를 반환합니다: return intResult; |
| 1062 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var doubleResult) |
| 1062 | if | 조건에 따라 분기합니다: if (double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var doubleResult)) |
| 1064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(doubleResult) |
| 1064 | return | 호출자에게 값 또는 제어를 반환합니다: return (int)Math.Round(doubleResult); |
| 1068 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadInt"]
 N0["L1050 foreach"]
 M -->|포함| N0
 N1["L1052 if"]
 N0 -->|포함| N1
 N2["L1057 if"]
 N0 -->|포함| N2
 N3["L1062 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L1071–1082

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1071–1082](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1071-L1082)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CRecipeShotMaskingPlan.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | double | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:883–883](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L883-L883) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1007–1007](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1007-L1007) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1008–1008](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1008-L1008) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1009–1009](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1009-L1009) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1010–1010](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1010-L1010) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1025–1025](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1025-L1025) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1025–1025](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1025-L1025) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1026–1026](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1026-L1026) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1026–1026](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1026-L1026) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1027–1027](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1027-L1027) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1027–1027](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1027-L1027) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1028–1028](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1028-L1028) | ReadDouble | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1028–1028](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1028-L1028) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1075 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1075 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1073 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys) |
| 1075 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 1075 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) |
| 1075 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value) && double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result)) |
| 1077 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |
| 1081 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDouble"]
 N0["L1073 foreach"]
 M -->|포함| N0
 N1["L1075 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PositiveModulo` · L1084–1087

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1084–1087](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1084-L1087)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CRecipeShotMaskingPlan.PositiveModulo(int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:44583:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |
| divisor | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:997–997](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L997-L997) | PositiveModulo | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:997–997](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L997-L997) | PositiveModulo | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:997–997](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L997-L997) | PositiveModulo | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1086 | return | 호출자에게 값 또는 제어를 반환합니다: return ((value % divisor) + divisor) % divisor; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FromPositiveOffset` · L1091–1094

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1091–1094](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1091-L1094)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT.FromPositiveOffset(double, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:56770:RecordStructDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1025–1025](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1025-L1025) | ST_MASKING_POINT.FromPositiveOffset | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1026–1026](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1026-L1026) | ST_MASKING_POINT.FromPositiveOffset | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1027–1027](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1027-L1027) | ST_MASKING_POINT.FromPositiveOffset | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1028–1028](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1028-L1028) | ST_MASKING_POINT.FromPositiveOffset | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1093 | new ST_MASKING_POINT | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_POINT.ST_MASKING_POINT(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1089 |
| 1093 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1093 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MASKING_POINT(Math.Abs(x), Math.Abs(y)) |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(x) |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(y) |
| 1093 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MASKING_POINT(Math.Abs(x), Math.Abs(y)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Touches` · L1099–1102

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1099–1102](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1099-L1102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_CORNER_MASKING_AREA.Touches(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:57056:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bounds | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:970–970](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L970-L970) | edgeArea.Touches | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1101 | Bounds.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>.Any<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>(System.Func<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT, bool>) |
| 1101 | area.Intersects | resolved | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.Intersects(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bounds.Any(area => area.Intersects(bounds)) |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: area.Intersects(bounds) |
| 1101 | return | 호출자에게 값 또는 제어를 반환합니다: return Bounds.Any(area => area.Intersects(bounds)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasMasking` · L1117–1123

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1117–1123](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1117-L1123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA.HasMasking |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:57690:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HasMasking` · L1119–1122

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1119–1122](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1119-L1122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MODEL_MASKING_AREA.HasMasking.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:57690:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1121 | return | 호출자에게 값 또는 제어를 반환합니다: return Holes.Count > 0 &#124;&#124; Edge is not null; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FromCenter` · L1128–1131

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1128–1131](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1128-L1131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.FromCenter(double, double, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:58028:RecordStructDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |
| halfSpan | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:956–956](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L956-L956) | ST_MASKING_RECT.FromCenter | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1130 | new ST_MASKING_RECT | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.ST_MASKING_RECT(double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MASKING_RECT(x - halfSpan, x + halfSpan, y - halfSpan, y + halfSpan) |
| 1130 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MASKING_RECT(x - halfSpan, x + halfSpan, y - halfSpan, y + halfSpan); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FromCorners` · L1133–1136

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1133–1136](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1133-L1136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.FromCorners(double, double, double, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:58028:RecordStructDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| left | double | None | False /  |
| right | double | None | False /  |
| top | double | None | False /  |
| bottom | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1180–1180](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1180-L1180) | ST_MASKING_RECT.FromCorners | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1135 | new ST_MASKING_RECT | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.ST_MASKING_RECT(double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1126 |
| 1135 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1135 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1135 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1135 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MASKING_RECT(Math.Min(left, right), Math.Max(left, right), Math.Min(top, bottom), Math.Max(top, bottom)) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(left, right) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(left, right) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(top, bottom) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(top, bottom) |
| 1135 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MASKING_RECT(Math.Min(left, right), Math.Max(left, right), Math.Min(top, bottom), Math.Max(top, bottom)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Intersects` · L1138–1141

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1138–1141](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1138-L1141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.Intersects(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:58028:RecordStructDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| other | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1101–1101](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1101-L1101) | area.Intersects | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1148–1148](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1148-L1148) | new ST_MASKING_RECT(X, X + SizeX, Y, Y + SizeY).Intersects | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1140 | return | 호출자에게 값 또는 제어를 반환합니다: return Left <= other.Right + Epsilon && Right >= other.Left - Epsilon && Top <= other.Bottom + Epsilon && Bottom >= other.Top - Epsilon; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Intersects` · L1146–1149

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1146–1149](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1146-L1149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_HOLE_AREA.Intersects(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:58907:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bounds | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:960–960](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L960-L960) | hole.Intersects | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1148 | new ST_MASKING_RECT(X, X + SizeX, Y, Y + SizeY).Intersects | resolved | bool Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.Intersects(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1138 |
| 1148 | new ST_MASKING_RECT | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.ST_MASKING_RECT(double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MASKING_RECT(X, X + SizeX, Y, Y + SizeY).Intersects(bounds) |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MASKING_RECT(X, X + SizeX, Y, Y + SizeY) |
| 1148 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MASKING_RECT(X, X + SizeX, Y, Y + SizeY).Intersects(bounds); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Create` · L1154–1171

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1154–1171](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1154-L1171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_CORNER_MASKING_AREA? Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA.Create(int, int, double, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_CORNER_MASKING_AREA? |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:59225:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| pixelCountX | int | None | False /  |
| pixelCountY | int | None | False /  |
| pixelSizeMillimeters | double | None | False /  |
| firstDoeCenterOffsetMillimeters | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:940–940](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L940-L940) | .Create | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1156 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1156 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1163 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1164 | Math.Max | resolved | int System.Math.Max(int, int) |
| 1165 | new List<ST_MASKING_RECT> | resolved | System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>.List(int) |
| 1166 | AddCorner | resolved | void Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA.AddCorner(System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1173 |
| 1167 | AddCorner | resolved | void Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA.AddCorner(System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1173 |
| 1168 | AddCorner | resolved | void Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA.AddCorner(System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1173 |
| 1169 | AddCorner | resolved | void Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA.AddCorner(System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1173 |
| 1170 | new ST_EDGE_CORNER_MASKING_AREA | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_CORNER_MASKING_AREA.ST_EDGE_CORNER_MASKING_AREA(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1097 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(pixelSizeMillimeters) |
| 1156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(firstDoeCenterOffsetMillimeters) |
| 1156 | if | 조건에 따라 분기합니다: if (pixelCountX <= 0 &#124;&#124; pixelCountY <= 0 &#124;&#124; !double.IsFinite(pixelSizeMillimeters) &#124;&#124; pixelSizeMillimeters <= 0.0 &#124;&#124; !double.IsFinite(firstDoeCenterOffsetMillimeters) &#124;&#124; firstDoeCenterOffsetMillimeters < 0.0) |
| 1158 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1161 | local-declaration | 지역 변수를 선언합니다: var leftPixelX = -firstDoeCenterOffsetMillimeters; |
| 1161 | variable-initializer | 변수의 초기값을 지정합니다: leftPixelX = -firstDoeCenterOffsetMillimeters |
| 1162 | local-declaration | 지역 변수를 선언합니다: var topPixelY = -firstDoeCenterOffsetMillimeters; |
| 1162 | variable-initializer | 변수의 초기값을 지정합니다: topPixelY = -firstDoeCenterOffsetMillimeters |
| 1163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, pixelCountX - 1) |
| 1163 | local-declaration | 지역 변수를 선언합니다: var rightPixelX = leftPixelX + (Math.Max(0, pixelCountX - 1) * pixelSizeMillimeters); |
| 1163 | variable-initializer | 변수의 초기값을 지정합니다: rightPixelX = leftPixelX + (Math.Max(0, pixelCountX - 1) * pixelSizeMillimeters) |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, pixelCountY - 1) |
| 1164 | local-declaration | 지역 변수를 선언합니다: var bottomPixelY = topPixelY + (Math.Max(0, pixelCountY - 1) * pixelSizeMillimeters); |
| 1164 | variable-initializer | 변수의 초기값을 지정합니다: bottomPixelY = topPixelY + (Math.Max(0, pixelCountY - 1) * pixelSizeMillimeters) |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_MASKING_RECT>(4) |
| 1165 | local-declaration | 지역 변수를 선언합니다: var bounds = new List<ST_MASKING_RECT>(4); |
| 1165 | variable-initializer | 변수의 초기값을 지정합니다: bounds = new List<ST_MASKING_RECT>(4) |
| 1166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCorner(bounds, leftPixelX, leftPixelX + UpLeft.X, topPixelY, topPixelY + UpLeft.Y) |
| 1167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCorner(bounds, rightPixelX - UpRight.X, rightPixelX, topPixelY, topPixelY + UpRight.Y) |
| 1168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCorner(bounds, leftPixelX, leftPixelX + DownLeft.X, bottomPixelY - DownLeft.Y, bottomPixelY) |
| 1169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCorner(bounds, rightPixelX - DownRight.X, rightPixelX, bottomPixelY - DownRight.Y, bottomPixelY) |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_EDGE_CORNER_MASKING_AREA(bounds) |
| 1170 | conditional-expression | 조건에 따라 결과식을 선택합니다: bounds.Count == 0 ? null : new ST_EDGE_CORNER_MASKING_AREA(bounds) |
| 1170 | return | 호출자에게 값 또는 제어를 반환합니다: return bounds.Count == 0 ? null : new ST_EDGE_CORNER_MASKING_AREA(bounds); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Create"]
 N0["L1156 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddCorner` · L1173–1181

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1173–1181](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1173-L1181)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_EDGE_MASKING_AREA.AddCorner(System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>, double, double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:59225:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bounds | System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT> | None | False /  |
| left | double | None | False /  |
| right | double | None | False /  |
| top | double | None | False /  |
| bottom | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1166–1166](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1166-L1166) | AddCorner | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1167–1167](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1167-L1167) | AddCorner | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1168–1168](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1168-L1168) | AddCorner | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1169–1169](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1169-L1169) | AddCorner | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1175 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1175 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1175 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1175 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1175 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1175 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1180 | bounds.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT>.Add(Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT) |
| 1180 | ST_MASKING_RECT.FromCorners | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT Drilling.Common.Recipe.CRecipeShotMaskingPlan.ST_MASKING_RECT.FromCorners(double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1133 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(left) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(right) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(top) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(bottom) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(right - left) |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(bottom - top) |
| 1175 | if | 조건에 따라 분기합니다: if (!double.IsFinite(left) &#124;&#124; !double.IsFinite(right) &#124;&#124; !double.IsFinite(top) &#124;&#124; !double.IsFinite(bottom) &#124;&#124; Math.Abs(right - left) <= Epsilon &#124;&#124; Math.Abs(bottom - top) <= Epsilon) |
| 1177 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.Add(ST_MASKING_RECT.FromCorners(left, right, top, bottom)) |
| 1180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_MASKING_RECT.FromCorners(left, right, top, bottom) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddCorner"]
 N0["L1175 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsParameterKey` · L1188–1205

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1188–1205](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1188-L1205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CReviewOffsetData.IsParameterKey(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1451–1451](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1451-L1451) | CReviewOffsetData.IsParameterKey | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7958–7958](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7958-L7958) | CReviewOffsetData.IsParameterKey | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8370–8370](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8370-L8370) | CReviewOffsetData.IsParameterKey | False |
| [tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L23-L23) | CReviewOffsetData.IsParameterKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1190 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1190 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1192 | key.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 1194 | key.IndexOf | resolved | int string.IndexOf(char, int) |
| 1195 | int.TryParse | resolved | bool int.TryParse(System.ReadOnlySpan<char>, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1195 | key.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int, int) |
| 1198 | key.LastIndexOf | resolved | int string.LastIndexOf(string, System.StringComparison) |
| 1202 | key.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int) |
| 1203 | field.Equals | resolved | bool System.ReadOnlySpan<char>.Equals(System.ReadOnlySpan<char>, System.StringComparison) |
| 1203 | field.Equals | resolved | bool System.ReadOnlySpan<char>.Equals(System.ReadOnlySpan<char>, System.StringComparison) |
| 1203 | field.Equals | resolved | bool System.ReadOnlySpan<char>.Equals(System.ReadOnlySpan<char>, System.StringComparison) |
| 1204 | field.Equals | resolved | bool System.ReadOnlySpan<char>.Equals(System.ReadOnlySpan<char>, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals("REVIEW_OFFSET_X", StringComparison.OrdinalIgnoreCase) |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals("REVIEW_OFFSET_Y", StringComparison.OrdinalIgnoreCase) |
| 1190 | if | 조건에 따라 분기합니다: if (key.Equals("REVIEW_OFFSET_X", StringComparison.OrdinalIgnoreCase) &#124;&#124; key.Equals("REVIEW_OFFSET_Y", StringComparison.OrdinalIgnoreCase)) |
| 1191 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.StartsWith("CELL", StringComparison.OrdinalIgnoreCase) |
| 1192 | if | 조건에 따라 분기합니다: if (!key.StartsWith("CELL", StringComparison.OrdinalIgnoreCase)) |
| 1193 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.IndexOf('_', 4) |
| 1194 | local-declaration | 지역 변수를 선언합니다: var separator = key.IndexOf('_', 4); |
| 1194 | variable-initializer | 변수의 초기값을 지정합니다: separator = key.IndexOf('_', 4) |
| 1195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(key.AsSpan(4, separator - 4), NumberStyles.None, CultureInfo.InvariantCulture, out var cellNo) |
| 1195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.AsSpan(4, separator - 4) |
| 1195 | if | 조건에 따라 분기합니다: if (separator < 5 &#124;&#124; !int.TryParse(key.AsSpan(4, separator - 4), NumberStyles.None, CultureInfo.InvariantCulture, out var cellNo) &#124;&#124; cellNo <= 0) |
| 1196 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1197 | local-declaration | 지역 변수를 선언합니다: const string marker = "_REVIEW_OFFSET_"; |
| 1197 | variable-initializer | 변수의 초기값을 지정합니다: marker = "_REVIEW_OFFSET_" |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.LastIndexOf(marker, StringComparison.OrdinalIgnoreCase) |
| 1198 | local-declaration | 지역 변수를 선언합니다: var markerAt = key.LastIndexOf(marker, StringComparison.OrdinalIgnoreCase); |
| 1198 | variable-initializer | 변수의 초기값을 지정합니다: markerAt = key.LastIndexOf(marker, StringComparison.OrdinalIgnoreCase) |
| 1200 | if | 조건에 따라 분기합니다: if (markerAt <= separator + 1) |
| 1201 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.AsSpan(markerAt + marker.Length) |
| 1202 | local-declaration | 지역 변수를 선언합니다: var field = key.AsSpan(markerAt + marker.Length); |
| 1202 | variable-initializer | 변수의 초기값을 지정합니다: field = key.AsSpan(markerAt + marker.Length) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.Equals("X", StringComparison.OrdinalIgnoreCase) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.Equals("Y", StringComparison.OrdinalIgnoreCase) |
| 1203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.Equals("SPACE", StringComparison.OrdinalIgnoreCase) |
| 1203 | return | 호출자에게 값 또는 제어를 반환합니다: return field.Equals("X", StringComparison.OrdinalIgnoreCase) &#124;&#124; field.Equals("Y", StringComparison.OrdinalIgnoreCase) &#124;&#124; field.Equals("SPACE", StringComparison.OrdinalIgnoreCase) &#124;&#124; field.Equals("STATE", StringComparison.OrdinalIg |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.Equals("STATE", StringComparison.OrdinalIgnoreCase) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsParameterKey"]
 N0["L1190 if"]
 M -->|포함| N0
 N1["L1192 if"]
 M -->|포함| N1
 N2["L1195 if"]
 M -->|포함| N2
 N3["L1200 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RemoveFromParameters` · L1207–1211

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1207–1211](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1207-L1211)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Recipe.CReviewOffsetData.RemoveFromParameters(System.Collections.Generic.IDictionary<string, string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L30-L30) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1273–1273](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1273-L1273) | RemoveFromParameters | False |
| [Drilling.Common/Station/CStationProcess.cs:1560–1560](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1560-L1560) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.UI/CRootView.cs:1997–1997](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1997-L1997) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L232-L232) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:792–792](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L792-L792) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1069–1069](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1069-L1069) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1224–1224](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1224-L1224) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L236-L236) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:812–812](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L812-L812) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:4411–4411](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L4411-L4411) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:4487–4487](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L4487-L4487) | CReviewOffsetData.RemoveFromParameters | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8129–8129](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8129-L8129) | CReviewOffsetData.RemoveFromParameters | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L24-L24) | CReviewOffsetData.RemoveFromParameters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1209 | parameters.Keys.Where(IsParameterKey).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1209 | parameters.Keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1210 | parameters.Remove | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IDictionary<string, string>.Remove(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.Keys.Where(IsParameterKey).ToArray() |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.Keys.Where(IsParameterKey) |
| 1209 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in parameters.Keys.Where(IsParameterKey).ToArray()) |
| 1210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.Remove(key) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RemoveFromParameters"]
 N0["L1209 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateRows` · L1213–1216

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1213–1216](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1213-L1216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Drilling.Common.Recipe.CReviewOffsetData.ValidateRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| source | string | None | False /  |
| lineNumbers | System.Collections.Generic.IReadOnlyList<int>? | None | True / null |
| token | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1271–1271](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1271-L1271) | ValidateRows | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:406–407](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L406-L407) | CReviewOffsetData.ValidateRows | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1215 | ValidateCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Drilling.Common.Recipe.CReviewOffsetData.ValidateCore(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken, out System.Collections.Generic.Dictionary<(int Cell, string Shot), int>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1238 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateCore(rows, source, lineNumbers, token, out _) |
| 1215 | return | 호출자에게 값 또는 제어를 반환합니다: return ValidateCore(rows, source, lineNumbers, token, out _); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FreezeRows` · L1218–1225

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1218–1225](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1218-L1225)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.Common.Recipe.CReviewOffsetData.FreezeRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| source | string | None | False /  |
| lineNumbers | System.Collections.Generic.IReadOnlyList<int>? | None | True / null |
| token | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1234–1234](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1234-L1234) | FreezeRows | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:983–983](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L983-L983) | CReviewOffsetData.FreezeRows | False |
| [Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L41-L41) | CReviewOffsetData.FreezeRows | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1221 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1223 | ValidateCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Drilling.Common.Recipe.CReviewOffsetData.ValidateCore(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken, out System.Collections.Generic.Dictionary<(int Cell, string Shot), int>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1238 |
| 1224 | new CReviewOffsetIndex | resolved | Drilling.Common.Recipe.CReviewOffsetIndex.CReviewOffsetIndex(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[], System.Collections.Generic.Dictionary<(int Cell, string Shot), int>) · Drilling.Common/Recipe/CReviewOffsetIndex.cs:8 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1222 | if | 조건에 따라 분기합니다: if (rows is CReviewOffsetIndex && lineNumbers is null) |
| 1222 | return | 호출자에게 값 또는 제어를 반환합니다: return rows; |
| 1223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateCore(rows, source, lineNumbers, token, out var positions) |
| 1223 | local-declaration | 지역 변수를 선언합니다: var normalized = ValidateCore(rows, source, lineNumbers, token, out var positions); |
| 1223 | variable-initializer | 변수의 초기값을 지정합니다: normalized = ValidateCore(rows, source, lineNumbers, token, out var positions) |
| 1224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetIndex(normalized, positions) |
| 1224 | return | 호출자에게 값 또는 제어를 반환합니다: return new CReviewOffsetIndex(normalized, positions); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FreezeRows"]
 N0["L1222 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Snapshot` · L1228–1230

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1228–1230](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1228-L1230)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.Snapshot(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L236-L236) | CReviewOffsetData.Snapshot | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L461-L461) | CReviewOffsetData.Snapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1230 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>, System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1229 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameters is CIndexedReviewParameters ? parameters : new Dictionary<string, string>(parameters, StringComparer.OrdinalIgnoreCase) |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(parameters, StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WithOffsets` · L1232–1236

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1232–1236](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1232-L1236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.WithOffsets(System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| file | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStationProcess.cs:1568–1568](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L1568-L1568) | CReviewOffsetData.WithOffsets | False |
| [Drilling.UI/CRootView.cs:2042–2042](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L2042-L2042) | CReviewOffsetData.WithOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L302-L302) | CReviewOffsetData.WithOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:805–805](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L805-L805) | CReviewOffsetData.WithOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1070–1070](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1070-L1070) | CReviewOffsetData.WithOffsets | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1225–1225](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1225-L1225) | CReviewOffsetData.WithOffsets | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:814–814](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L814-L814) | CReviewOffsetData.WithOffsets | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:5918–5918](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L5918-L5918) | CReviewOffsetData.WithOffsets | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8130–8130](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8130-L8130) | CReviewOffsetData.WithOffsets | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8161–8161](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8161-L8161) | CReviewOffsetData.WithOffsets | False |
| [Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L46-L46) | CReviewOffsetData.WithOffsets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1234 | FreezeRows | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.Common.Recipe.CReviewOffsetData.FreezeRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1218 |
| 1234 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1235 | new CIndexedReviewParameters | resolved | Drilling.Common.Recipe.CIndexedReviewParameters.CIndexedReviewParameters(System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Recipe.CReviewOffsetIndex) · Drilling.Common/Recipe/CReviewOffsetIndex.cs:26 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreezeRows(file.Rows, string.IsNullOrWhiteSpace(file.FilePath) ? file.FileName : file.FilePath) |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(file.FilePath) |
| 1234 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(file.FilePath) ? file.FileName : file.FilePath |
| 1234 | local-declaration | 지역 변수를 선언합니다: var rows = FreezeRows(file.Rows, string.IsNullOrWhiteSpace(file.FilePath) ? file.FileName : file.FilePath); |
| 1234 | variable-initializer | 변수의 초기값을 지정합니다: rows = FreezeRows(file.Rows, string.IsNullOrWhiteSpace(file.FilePath) ? file.FileName : file.FilePath) |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CIndexedReviewParameters(parameters, (CReviewOffsetIndex)rows) |
| 1235 | return | 호출자에게 값 또는 제어를 반환합니다: return new CIndexedReviewParameters(parameters, (CReviewOffsetIndex)rows); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateCore` · L1238–1266

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1238–1266](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1238-L1266)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Drilling.Common.Recipe.CReviewOffsetData.ValidateCore(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken, out System.Collections.Generic.Dictionary<(int Cell, string Shot), int>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| source | string | None | False /  |
| lineNumbers | System.Collections.Generic.IReadOnlyList<int>? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| seen | System.Collections.Generic.Dictionary<(int Cell, string Shot), int> | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1215–1215](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1215-L1215) | ValidateCore | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1223–1223](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1223-L1223) | ValidateCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1242 | new Dictionary<(int Cell, string Shot), int> | resolved | System.Collections.Generic.Dictionary<(int Cell, string Shot), int>.Dictionary(int) |
| 1245 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1249 | new CReviewOffsetValidationException | resolved | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1322 |
| 1250 | (row.ShotId ?? "").Trim().Replace('-', '_').Replace('.', '_').ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1250 | (row.ShotId ?? "").Trim().Replace('-', '_').Replace | resolved | string string.Replace(char, char) |
| 1250 | (row.ShotId ?? "").Trim().Replace | resolved | string string.Replace(char, char) |
| 1250 | (row.ShotId ?? "").Trim | resolved | string string.Trim() |
| 1252 | new CReviewOffsetValidationException | resolved | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1322 |
| 1253 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1253 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1254 | new CReviewOffsetValidationException | resolved | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1322 |
| 1256 | new CReviewOffsetValidationException | resolved | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1322 |
| 1257 | seen.TryAdd | resolved | bool System.Collections.Generic.Dictionary<(int Cell, string Shot), int>.TryAdd((int Cell, string Shot), int) |
| 1258 | new CReviewOffsetValidationException | resolved | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1322 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1241 | local-declaration | 지역 변수를 선언합니다: var normalized = new ST_REVIEW_OFFSET_ROW[rows.Count]; |
| 1241 | variable-initializer | 변수의 초기값을 지정합니다: normalized = new ST_REVIEW_OFFSET_ROW[rows.Count] |
| 1242 | assignment | 값을 대상에 대입합니다: seen = new Dictionary<(int Cell, string Shot), int>(rows.Count) |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<(int Cell, string Shot), int>(rows.Count) |
| 1243 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 1243 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < rows.Count; index++) |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 1246 | local-declaration | 지역 변수를 선언합니다: var line = lineNumbers?[index] ?? index + 2; |
| 1246 | variable-initializer | 변수의 초기값을 지정합니다: line = lineNumbers?[index] ?? index + 2 |
| 1247 | local-declaration | 지역 변수를 선언합니다: var row = rows[index]; |
| 1247 | variable-initializer | 변수의 초기값을 지정합니다: row = rows[index] |
| 1248 | if | 조건에 따라 분기합니다: if (row is null) |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetValidationException(source, line, "Offset 행이 비어 있습니다.") |
| 1249 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetValidationException(source, line, "Offset 행이 비어 있습니다."); |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (row.ShotId ?? "").Trim().Replace('-', '_').Replace('.', '_').ToUpperInvariant() |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (row.ShotId ?? "").Trim().Replace('-', '_').Replace('.', '_') |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (row.ShotId ?? "").Trim().Replace('-', '_') |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (row.ShotId ?? "").Trim() |
| 1250 | local-declaration | 지역 변수를 선언합니다: var shot = (row.ShotId ?? "").Trim().Replace('-', '_').Replace('.', '_').ToUpperInvariant(); |
| 1250 | variable-initializer | 변수의 초기값을 지정합니다: shot = (row.ShotId ?? "").Trim().Replace('-', '_').Replace('.', '_').ToUpperInvariant() |
| 1251 | if | 조건에 따라 분기합니다: if (row.CellId <= 0 &#124;&#124; shot.Length == 0) |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetValidationException(source, line, "Cell 번호는 1 이상이고 Shot 이름은 비어 있지 않아야 합니다.") |
| 1252 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetValidationException(source, line, "Cell 번호는 1 이상이고 Shot 이름은 비어 있지 않아야 합니다."); |
| 1253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(row.ReviewOffsetX) |
| 1253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(row.ReviewOffsetY) |
| 1253 | if | 조건에 따라 분기합니다: if (!double.IsFinite(row.ReviewOffsetX) &#124;&#124; !double.IsFinite(row.ReviewOffsetY)) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetValidationException(source, line, $"Cell{row.CellId} / {shot}: Offset X/Y에 NaN 또는 무한대를 사용할 수 없습니다.") |
| 1254 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetValidationException(source, line, $"Cell{row.CellId} / {shot}: Offset X/Y에 NaN 또는 무한대를 사용할 수 없습니다."); |
| 1255 | if | 조건에 따라 분기합니다: if (row.IsMeasurementOffsetInitialized && (row.ReviewOffsetX != 0 &#124;&#124; row.ReviewOffsetY != 0)) |
| 1256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetValidationException(source, line, $"Cell{row.CellId} / {shot}: 초기화 상태에 0이 아닌 보정값을 사용할 수 없습니다.") |
| 1256 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetValidationException(source, line, $"Cell{row.CellId} / {shot}: 초기화 상태에 0이 아닌 보정값을 사용할 수 없습니다."); |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.TryAdd((row.CellId, shot), index) |
| 1257 | if | 조건에 따라 분기합니다: if (!seen.TryAdd((row.CellId, shot), index)) |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetValidationException(source, line, $"Cell{row.CellId} / {shot}이 중복되어 있습니다. 최초 행: {lineNumbers?[seen[(row.CellId, shot)]] ?? seen[(row.CellId, shot)] + 2}.") |
| 1258 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetValidationException(source, line, $"Cell{row.CellId} / {shot}이 중복되어 있습니다. 최초 행: {lineNumbers?[seen[(row.CellId, shot)]] ?? seen[(row.CellId, shot)] + 2}."); |
| 1259 | assignment | 값을 대상에 대입합니다: normalized[index] = row.ShotId == shot ? row : row with { ShotId = shot } |
| 1259 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.ShotId == shot ? row : row with { ShotId = shot } |
| 1261 | assignment | 값을 대상에 대입합니다: ShotId = shot |
| 1265 | return | 호출자에게 값 또는 제어를 반환합니다: return normalized; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateCore"]
 N0["L1243 for"]
 M -->|포함| N0
 N1["L1248 if"]
 N0 -->|포함| N1
 N2["L1251 if"]
 N0 -->|포함| N2
 N3["L1253 if"]
 N0 -->|포함| N3
 N4["L1255 if"]
 N0 -->|포함| N4
 N5["L1257 if"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyToParameters` · L1268–1284

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1268–1284](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1268-L1284)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Recipe.CReviewOffsetData.ApplyToParameters(System.Collections.Generic.IDictionary<string, string>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IDictionary<string, string> | None | False /  |
| file | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:1190–1190](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L1190-L1190) | CReviewOffsetData.ApplyToParameters | False |
| [Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L52-L52) | CReviewOffsetData.ApplyToParameters | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L20-L20) | CReviewOffsetData.ApplyToParameters | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L22-L22) | CReviewOffsetData.ApplyToParameters | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L23-L23) | CReviewOffsetData.ApplyToParameters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1271 | ValidateRows | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Drilling.Common.Recipe.CReviewOffsetData.ValidateRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1213 |
| 1271 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1273 | RemoveFromParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.RemoveFromParameters(System.Collections.Generic.IDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1207 |
| 1277 | row.ReviewOffsetX.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1278 | row.ReviewOffsetY.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateRows(file.Rows, string.IsNullOrWhiteSpace(file.FilePath) ? file.FileName : file.FilePath) |
| 1271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(file.FilePath) |
| 1271 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(file.FilePath) ? file.FileName : file.FilePath |
| 1271 | local-declaration | 지역 변수를 선언합니다: var rows = ValidateRows(file.Rows, string.IsNullOrWhiteSpace(file.FilePath) ? file.FileName : file.FilePath); |
| 1271 | variable-initializer | 변수의 초기값을 지정합니다: rows = ValidateRows(file.Rows, string.IsNullOrWhiteSpace(file.FilePath) ? file.FileName : file.FilePath) |
| 1273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RemoveFromParameters(parameters) |
| 1274 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rows) |
| 1276 | local-declaration | 지역 변수를 선언합니다: var prefix = $"CELL{row.CellId}_{row.ShotId}_REVIEW_OFFSET_"; |
| 1276 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"CELL{row.CellId}_{row.ShotId}_REVIEW_OFFSET_" |
| 1277 | assignment | 값을 대상에 대입합니다: parameters[$"{prefix}X"] = row.ReviewOffsetX.ToString("R", CultureInfo.InvariantCulture) |
| 1277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ReviewOffsetX.ToString("R", CultureInfo.InvariantCulture) |
| 1278 | assignment | 값을 대상에 대입합니다: parameters[$"{prefix}Y"] = row.ReviewOffsetY.ToString("R", CultureInfo.InvariantCulture) |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ReviewOffsetY.ToString("R", CultureInfo.InvariantCulture) |
| 1279 | assignment | 값을 대상에 대입합니다: parameters[$"{prefix}SPACE"] = row.IsDesignCoordinate ? "DESIGN" : "SCANNER" |
| 1279 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsDesignCoordinate ? "DESIGN" : "SCANNER" |
| 1282 | assignment | 값을 대상에 대입합니다: parameters[$"{prefix}STATE"] = row.IsMeasurementOffsetInitialized ? "INITIALIZED" : "MEASURED" |
| 1282 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsMeasurementOffsetInitialized ? "INITIALIZED" : "MEASURED" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyToParameters"]
 N0["L1274 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasMeasurementValue` · L1288–1301

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1288–1301](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1288-L1301)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CReviewOffsetData.HasMeasurementValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Whether a saved per-Shot value represents measurement-derived history.
        /// Missing rows and explicit Init are empty; an actual saved zero remains a value.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| prefix | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6043–6044](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6043-L6044) | CReviewOffsetData.HasMeasurementValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7536–7537](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7536-L7537) | CReviewOffsetData.HasMeasurementValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7920–7921](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7920-L7921) | CReviewOffsetData.HasMeasurementValue | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8453–8454](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8453-L8454) | CReviewOffsetData.HasMeasurementValue | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3884–3884](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3884-L3884) | CReviewOffsetData.HasMeasurementValue | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:4524–4524](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4524-L4524) | CReviewOffsetData.HasMeasurementValue | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:4545–4545](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4545-L4545) | CReviewOffsetData.HasMeasurementValue | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L20-L20) | CReviewOffsetData.HasMeasurementValue | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L22-L22) | CReviewOffsetData.HasMeasurementValue | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L23-L23) | CReviewOffsetData.HasMeasurementValue | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L28-L28) | CReviewOffsetData.HasMeasurementValue | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L29-L29) | CReviewOffsetData.HasMeasurementValue | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L29-L29) | CReviewOffsetData.HasMeasurementValue | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L30-L30) | CReviewOffsetData.HasMeasurementValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1290 | parameters.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 1290 | parameters.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 1291 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1292 | state.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1292 | state.Trim | resolved | string string.Trim() |
| 1296 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.ContainsKey($"{prefix}X") |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.ContainsKey($"{prefix}Y") |
| 1290 | local-declaration | 지역 변수를 선언합니다: var hasPair = parameters.ContainsKey($"{prefix}X") && parameters.ContainsKey($"{prefix}Y"); |
| 1290 | variable-initializer | 변수의 초기값을 지정합니다: hasPair = parameters.ContainsKey($"{prefix}X") && parameters.ContainsKey($"{prefix}Y") |
| 1291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue($"{prefix}STATE", out var state) |
| 1291 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue($"{prefix}STATE", out var state)) |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Trim().ToUpperInvariant() |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Trim() |
| 1292 | return | 호출자에게 값 또는 제어를 반환합니다: return state.Trim().ToUpperInvariant() switch { "INITIALIZED" => false, "MEASURED" => hasPair, _ => throw new InvalidOperationException($"Invalid Review Offset state: {state}") }; |
| 1292 | switch-expression | 값별 결과식을 선택합니다: state.Trim().ToUpperInvariant() switch { "INITIALIZED" => false, "MEASURED" => hasPair, _ => throw new InvalidOperationException($"Invalid Review Offset state: {state}") } |
| 1296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Invalid Review Offset state: {state}") |
| 1296 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Invalid Review Offset state: {state}") |
| 1300 | return | 호출자에게 값 또는 제어를 반환합니다: return hasPair; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HasMeasurementValue"]
 N0["L1291 if"]
 M -->|포함| N0
 N1["L1292 switch-expression"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsDesignCoordinate` · L1303–1311

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1303–1311](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1303-L1311)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CReviewOffsetData.IsDesignCoordinate(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| prefix | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:357–357](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L357-L357) | CReviewOffsetData.IsDesignCoordinate | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7944–7944](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7944-L7944) | CReviewOffsetData.IsDesignCoordinate | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8452–8452](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8452-L8452) | CReviewOffsetData.IsDesignCoordinate | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:4528–4528](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4528-L4528) | CReviewOffsetData.IsDesignCoordinate | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:4547–4547](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4547-L4547) | CReviewOffsetData.IsDesignCoordinate | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/Program.cs#L116-L116) | CReviewOffsetData.IsDesignCoordinate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1305 | parameters.GetValueOrDefault($"{prefix}SPACE", "SCANNER").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1305 | parameters.GetValueOrDefault($"{prefix}SPACE", "SCANNER").Trim | resolved | string string.Trim() |
| 1305 | parameters.GetValueOrDefault | resolved | string System.Collections.Generic.IReadOnlyDictionary<string, string>.GetValueOrDefault<string, string>(string, string) |
| 1310 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.GetValueOrDefault($"{prefix}SPACE", "SCANNER").Trim().ToUpperInvariant() |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.GetValueOrDefault($"{prefix}SPACE", "SCANNER").Trim() |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.GetValueOrDefault($"{prefix}SPACE", "SCANNER") |
| 1305 | local-declaration | 지역 변수를 선언합니다: var space = parameters.GetValueOrDefault($"{prefix}SPACE", "SCANNER").Trim().ToUpperInvariant(); |
| 1305 | variable-initializer | 변수의 초기값을 지정합니다: space = parameters.GetValueOrDefault($"{prefix}SPACE", "SCANNER").Trim().ToUpperInvariant() |
| 1306 | return | 호출자에게 값 또는 제어를 반환합니다: return space switch { "DESIGN" => true, "SCANNER" => false, _ => throw new InvalidOperationException($"Invalid Review Offset coordinate space: {space}")}; |
| 1306 | switch-expression | 값별 결과식을 선택합니다: space switch { "DESIGN" => true, "SCANNER" => false, _ => throw new InvalidOperationException($"Invalid Review Offset coordinate space: {space}")} |
| 1310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Invalid Review Offset coordinate space: {space}") |
| 1310 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Invalid Review Offset coordinate space: {space}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsDesignCoordinate"]
 N0["L1306 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToScanner` · L1313–1313

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1313–1313](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1313-L1313)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double X, double Y) Drilling.Common.Recipe.CReviewOffsetData.ToScanner(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | (double X, double Y) |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |
| isDesign | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6024–6024](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6024-L6024) | CReviewOffsetData.ToScanner | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L31-L31) | CReviewOffsetData.ToScanner | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1313 | CScannerAxisTransform.DesignOffsetToScanner | resolved | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.DesignOffsetToScanner(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1381 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.DesignOffsetToScanner(parameters, headNo, x, y) |
| 1313 | conditional-expression | 조건에 따라 결과식을 선택합니다: isDesign ? CScannerAxisTransform.DesignOffsetToScanner(parameters, headNo, x, y) : (x, y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToDesign` · L1314–1314

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1314–1314](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1314-L1314)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double X, double Y) Drilling.Common.Recipe.CReviewOffsetData.ToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | (double X, double Y) |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61470:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |
| isDesign | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7944–7944](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7944-L7944) | CReviewOffsetData.ToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8452–8452](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8452-L8452) | CReviewOffsetData.ToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:4529–4529](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4529-L4529) | CReviewOffsetData.ToDesign | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/Program.cs#L116-L116) | CReviewOffsetData.ToDesign | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1314 | CScannerAxisTransform.ScannerOffsetToDesign | resolved | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.ScannerOffsetToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.ScannerOffsetToDesign(parameters, headNo, x, y) |
| 1314 | conditional-expression | 조건에 따라 결과식을 선택합니다: isDesign ? (x, y) : CScannerAxisTransform.ScannerOffsetToDesign(parameters, headNo, x, y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FilePath` · L1319–1319

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1319–1319](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1319-L1319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CReviewOffsetValidationException.FilePath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:69902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FilePath` · L1319–1319

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1319–1319](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1319-L1319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CReviewOffsetValidationException.FilePath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:69902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RowNumber` · L1320–1320

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1320–1320](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1320-L1320)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CReviewOffsetValidationException.RowNumber |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:69902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RowNumber` · L1320–1320

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1320–1320](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1320-L1320)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CReviewOffsetValidationException.RowNumber.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:69902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L1322–1326

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1322–1326](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1322-L1326)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:69902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | string | None | False /  |
| rowNumber | int | None | False /  |
| reason | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1249–1249](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1249-L1249) | new CReviewOffsetValidationException | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1252–1252](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1252-L1252) | new CReviewOffsetValidationException | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1254–1254](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1254-L1254) | new CReviewOffsetValidationException | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1256–1256](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1256-L1256) | new CReviewOffsetValidationException | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1258–1258](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1258-L1258) | new CReviewOffsetValidationException | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:979–979](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L979-L979) | new CReviewOffsetValidationException | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:993–993](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L993-L993) | new CReviewOffsetValidationException | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1322 | conditional-expression | 조건에 따라 결과식을 선택합니다: rowNumber > 0 ? $"행: {rowNumber}\n" : "" |
| 1324 | assignment | 값을 대상에 대입합니다: FilePath = source |
| 1325 | assignment | 값을 대상에 대입합니다: RowNumber = rowNumber |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L1331–1349

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331–1349](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1331-L1349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | (double X, double Y) |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70373:RecordStructDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Correction/CDefaultOffsetCalibration.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Correction/CDefaultOffsetCalibration.cs#L156-L156) | transform.Apply | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L204-L204) | preparedShot.ScannerTransform.Apply | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L205-L205) | preparedShot.ScannerTransform.Apply | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L206-L206) | preparedShot.ScannerTransform.Apply | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L207-L207) | preparedShot.ScannerTransform.Apply | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L210-L210) | preparedShot.ScannerTransform.Apply | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L212-L212) | preparedShot.ScannerTransform.Apply | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L217-L217) | preparedShot.ScannerTransform.Apply | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1385–1385](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1385-L1385) | Read(parameters, headNo).Apply | False |
| [Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L32-L32) | CScannerAxisTransform.Read(parameters, headNo).Apply | False |
| [Drilling.Common/Review/CReviewManager.cs:3730–3730](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L3730-L3730) | scannerAxisTransform.Apply | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:939–939](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L939-L939) | CScannerAxisTransform.Read(common, head.HeadNo).Apply | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1007–1007](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L1007-L1007) | transform.Apply | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1445–1445](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1445-L1445) | CScannerAxisTransform.Read(_parameters, Math.Max(1, head)).Apply | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7523–7523](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7523-L7523) | CScannerAxisTransform.Read(_parameters, shot.HeadNo).Apply | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7527–7527](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7527-L7527) | CScannerAxisTransform.Read(_parameters, shot.HeadNo).Apply | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3777–3777](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3777-L3777) | scannerTransform.Apply | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3778–3778](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3778-L3778) | scannerTransform.Apply | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:4195–4195](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4195-L4195) | transform.Apply | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:4196–4196](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4196-L4196) | transform.Apply | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1333 | if | 조건에 따라 분기합니다: if (XyFlip) |
| 1335 | assignment | 값을 대상에 대입합니다: (x, y) = (y, x) |
| 1338 | if | 조건에 따라 분기합니다: if (XFlip) |
| 1340 | assignment | 값을 대상에 대입합니다: x = -x |
| 1343 | if | 조건에 따라 분기합니다: if (YFlip) |
| 1345 | assignment | 값을 대상에 대입합니다: y = -y |
| 1348 | return | 호출자에게 값 또는 제어를 반환합니다: return (x, y); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Apply"]
 N0["L1333 if"]
 M -->|포함| N0
 N1["L1338 if"]
 M -->|포함| N1
 N2["L1343 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadStageDirection` · L1354–1354

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1354–1354](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1354-L1354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CScannerAxisTransform.ReadStageDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Correction/CDefaultOffsetCalibration.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Correction/CDefaultOffsetCalibration.cs#L110-L110) | CScannerAxisTransform.ReadStageDirection | False |
| [Drilling.Common/Correction/CDefaultOffsetCalibration.cs:251–251](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Correction/CDefaultOffsetCalibration.cs#L251-L251) | CScannerAxisTransform.ReadStageDirection | False |
| [Drilling.Common/Review/CAutoFineReviewCoordinator.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L229-L229) | CScannerAxisTransform.ReadStageDirection | False |
| [Drilling.Common/Review/CReviewMeasurementOffset.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewMeasurementOffset.cs#L18-L18) | CScannerAxisTransform.ReadStageDirection | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3993–3993](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3993-L3993) | CScannerAxisTransform.ReadStageDirection | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6426–6426](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6426-L6426) | CScannerAxisTransform.ReadStageDirection | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6522–6522](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6522-L6522) | CScannerAxisTransform.ReadStageDirection | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7737–7737](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7737-L7737) | CScannerAxisTransform.ReadStageDirection | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7773–7773](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7773-L7773) | CScannerAxisTransform.ReadStageDirection | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L96-L96) | CScannerAxisTransform.ReadStageDirection | False |
| [Drilling.UI/Menu/Menus/CMenuReview.cs:6066–6066](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuReview.cs#L6066-L6066) | CScannerAxisTransform.ReadStageDirection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1354 | CShotCoordinatePlanBuilder.ReadDirection | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:552 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.ReadDirection(parameters, -1.0, "STAGE_SCAN_DIRECTION_Y") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateDefault` · L1355–1358

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1355–1358](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1355-L1358)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.CreateDefault(int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1363–1363](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1363-L1363) | CreateDefault | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1370–1370](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1370-L1370) | CreateDefault | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1357 | new ST_SCANNER_AXIS_TRANSFORM | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.ST_SCANNER_AXIS_TRANSFORM(bool, bool, bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1329 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SCANNER_AXIS_TRANSFORM(false, false, false) |
| 1357 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_SCANNER_AXIS_TRANSFORM(false, false, false); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Read` · L1360–1365

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1360–1365](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1360-L1365)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Correction/CDefaultOffsetCalibration.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Correction/CDefaultOffsetCalibration.cs#L152-L152) | CScannerAxisTransform.Read | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L125-L125) | CScannerAxisTransform.Read | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1385–1385](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1385-L1385) | Read | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1395–1395](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1395-L1395) | Read | False |
| [Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L32-L32) | CScannerAxisTransform.Read | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:939–939](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L939-L939) | CScannerAxisTransform.Read | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:982–982](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Script/CAutomation1ScriptFile.cs#L982-L982) | CScannerAxisTransform.Read | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1445–1445](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1445-L1445) | CScannerAxisTransform.Read | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6033–6033](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6033-L6033) | CScannerAxisTransform.Read | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7504–7504](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7504-L7504) | CScannerAxisTransform.Read | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7523–7523](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7523-L7523) | CScannerAxisTransform.Read | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7527–7527](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7527-L7527) | CScannerAxisTransform.Read | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3775–3775](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3775-L3775) | CScannerAxisTransform.Read | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:4158–4158](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4158-L4158) | CScannerAxisTransform.Read | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L32-L32) | CScannerAxisTransform.Read | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1362 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 1363 | CreateDefault | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.CreateDefault(int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1355 |
| 1364 | new ST_SCANNER_AXIS_TRANSFORM | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.ST_SCANNER_AXIS_TRANSFORM(bool, bool, bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1329 |
| 1364 | ReadOnOff | resolved | bool Drilling.Common.Recipe.CScannerAxisTransform.ReadOnOff(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1405 |
| 1364 | ReadOnOff | resolved | bool Drilling.Common.Recipe.CScannerAxisTransform.ReadOnOff(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1405 |
| 1364 | ReadOnOff | resolved | bool Drilling.Common.Recipe.CScannerAxisTransform.ReadOnOff(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1405 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(parameters) |
| 1363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateDefault(headNo) |
| 1363 | local-declaration | 지역 변수를 선언합니다: var defaults = CreateDefault(headNo); |
| 1363 | variable-initializer | 변수의 초기값을 지정합니다: defaults = CreateDefault(headNo) |
| 1364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SCANNER_AXIS_TRANSFORM(ReadOnOff(parameters, defaults.XyFlip, $"H{headNo:00}_SCANNER_XY_FLIP"), ReadOnOff(parameters, defaults.XFlip, $"H{headNo:00}_SCANNER_X_FLIP"), ReadOnOff(parameters, defaults.YFlip, $"H{head… |
| 1364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOnOff(parameters, defaults.XyFlip, $"H{headNo:00}_SCANNER_XY_FLIP") |
| 1364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOnOff(parameters, defaults.XFlip, $"H{headNo:00}_SCANNER_X_FLIP") |
| 1364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOnOff(parameters, defaults.YFlip, $"H{headNo:00}_SCANNER_Y_FLIP") |
| 1364 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_SCANNER_AXIS_TRANSFORM(ReadOnOff(parameters, defaults.XyFlip, $"H{headNo:00}_SCANNER_XY_FLIP"), ReadOnOff(parameters, defaults.XFlip, $"H{headNo:00}_SCANNER_X_FLIP"), ReadOnOff(parameters, defaults.YFlip, $"H{headNo: |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Read` · L1367–1372

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1367–1372](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1367-L1372)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewManager.cs:479–479](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CReviewManager.cs#L479-L479) | CScannerAxisTransform.Read | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:2431–2431](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2431-L2431) | CScannerAxisTransform.Read | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1369 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 1370 | CreateDefault | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.CreateDefault(int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1355 |
| 1371 | new ST_SCANNER_AXIS_TRANSFORM | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.ST_SCANNER_AXIS_TRANSFORM(bool, bool, bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1329 |
| 1371 | ReadOnOff | resolved | bool Drilling.Common.Recipe.CScannerAxisTransform.ReadOnOff(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, bool, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1410 |
| 1371 | ReadOnOff | resolved | bool Drilling.Common.Recipe.CScannerAxisTransform.ReadOnOff(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, bool, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1410 |
| 1371 | ReadOnOff | resolved | bool Drilling.Common.Recipe.CScannerAxisTransform.ReadOnOff(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, bool, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1410 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(settings) |
| 1370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateDefault(headNo) |
| 1370 | local-declaration | 지역 변수를 선언합니다: var defaults = CreateDefault(headNo); |
| 1370 | variable-initializer | 변수의 초기값을 지정합니다: defaults = CreateDefault(headNo) |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SCANNER_AXIS_TRANSFORM(ReadOnOff(settings, defaults.XyFlip, $"H{headNo:00}_SCANNER_XY_FLIP"), ReadOnOff(settings, defaults.XFlip, $"H{headNo:00}_SCANNER_X_FLIP"), ReadOnOff(settings, defaults.YFlip, $"H{headNo:00}… |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOnOff(settings, defaults.XyFlip, $"H{headNo:00}_SCANNER_XY_FLIP") |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOnOff(settings, defaults.XFlip, $"H{headNo:00}_SCANNER_X_FLIP") |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOnOff(settings, defaults.YFlip, $"H{headNo:00}_SCANNER_Y_FLIP") |
| 1371 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_SCANNER_AXIS_TRANSFORM(ReadOnOff(settings, defaults.XyFlip, $"H{headNo:00}_SCANNER_XY_FLIP"), ReadOnOff(settings, defaults.XFlip, $"H{headNo:00}_SCANNER_X_FLIP"), ReadOnOff(settings, defaults.YFlip, $"H{headNo:00}_SC |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DesignOffsetToScanner` · L1374–1379

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1374–1379](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1374-L1379)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.DesignOffsetToScanner(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, double, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | (double X, double Y) |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| headNo | int | None | False /  |
| offsetX | double | None | False /  |
| offsetY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:4295–4295](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L4295-L4295) | CScannerAxisTransform.DesignOffsetToScanner | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1376 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 1377 | settings.GroupBy(setting => string.IsNullOrWhiteSpace(setting.Key) ? setting.Name : setting.Key, StringComparer.OrdinalIgnoreCase).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_SYSTEM_PARAMETER>>.ToDictionary<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, string, string>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, string>, System.Func<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1377 | settings.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Managers.ST_SYSTEM_PARAMETER>> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.GroupBy<Drilling.Common.Managers.ST_SYSTEM_PARAMETER, string>(System.Func<Drilling.Common.Managers.ST_SYSTEM_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1377 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1377 | group.Last | resolved | Drilling.Common.Managers.ST_SYSTEM_PARAMETER System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.Last<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>() |
| 1378 | DesignOffsetToScanner | resolved | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.DesignOffsetToScanner(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1381 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(settings) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.GroupBy(setting => string.IsNullOrWhiteSpace(setting.Key) ? setting.Name : setting.Key, StringComparer.OrdinalIgnoreCase).ToDictionary(group => group.Key, group => group.Last().Value, StringComparer.OrdinalIgnor… |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.GroupBy(setting => string.IsNullOrWhiteSpace(setting.Key) ? setting.Name : setting.Key, StringComparer.OrdinalIgnoreCase) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(setting.Key) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Last() |
| 1377 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(setting.Key) ? setting.Name : setting.Key |
| 1377 | local-declaration | 지역 변수를 선언합니다: var parameters = settings.GroupBy(setting => string.IsNullOrWhiteSpace(setting.Key) ? setting.Name : setting.Key, StringComparer.OrdinalIgnoreCase).ToDictionary(group => group.Key, group => group.Last().Value, StringComparer.Ordin |
| 1377 | variable-initializer | 변수의 초기값을 지정합니다: parameters = settings.GroupBy(setting => string.IsNullOrWhiteSpace(setting.Key) ? setting.Name : setting.Key, StringComparer.OrdinalIgnoreCase).ToDictionary(group => group.Key, group => group.Last().Value, StringComparer.OrdinalIg |
| 1378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DesignOffsetToScanner(parameters, headNo, offsetX, offsetY) |
| 1378 | return | 호출자에게 값 또는 제어를 반환합니다: return DesignOffsetToScanner(parameters, headNo, offsetX, offsetY); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DesignOffsetToScanner` · L1381–1386

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1381–1386](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1381-L1386)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.DesignOffsetToScanner(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | (double X, double Y) |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |
| offsetX | double | None | False /  |
| offsetY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1313–1313](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1313-L1313) | CScannerAxisTransform.DesignOffsetToScanner | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1378–1378](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1378-L1378) | DesignOffsetToScanner | False |
| [Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L69-L69) | CScannerAxisTransform.DesignOffsetToScanner | False |
| [Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:75–77](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L75-L77) | CScannerAxisTransform.DesignOffsetToScanner | False |
| [Drilling.UI/CRootView.cs:2009–2009](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L2009-L2009) | CScannerAxisTransform.DesignOffsetToScanner | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L44-L44) | CScannerAxisTransform.DesignOffsetToScanner | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1383 | CShotCoordinatePlanBuilder.ReadDirection | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:552 |
| 1385 | Read(parameters, headNo).Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 1385 | Read | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1360 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.ReadDirection(parameters, -1.0, "STAGE_SCAN_DIRECTION_Y") |
| 1383 | local-declaration | 지역 변수를 선언합니다: var stageDirectionY = CShotCoordinatePlanBuilder.ReadDirection(parameters, -1.0, "STAGE_SCAN_DIRECTION_Y"); |
| 1383 | variable-initializer | 변수의 초기값을 지정합니다: stageDirectionY = CShotCoordinatePlanBuilder.ReadDirection(parameters, -1.0, "STAGE_SCAN_DIRECTION_Y") |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Read(parameters, headNo).Apply(offsetX, offsetY * stageDirectionY) |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Read(parameters, headNo) |
| 1385 | return | 호출자에게 값 또는 제어를 반환합니다: return Read(parameters, headNo).Apply(offsetX, offsetY * stageDirectionY); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Format` · L1388–1391

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1388–1391](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1388-L1391)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CScannerAxisTransform.Format(Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| transform | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:2387–2387](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2387-L2387) | CScannerAxisTransform.Format | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6033–6033](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6033-L6033) | CScannerAxisTransform.Format | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7504–7504](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7504-L7504) | CScannerAxisTransform.Format | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1390 | FormatOnOff | resolved | string Drilling.Common.Recipe.CScannerAxisTransform.FormatOnOff(bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1444 |
| 1390 | FormatOnOff | resolved | string Drilling.Common.Recipe.CScannerAxisTransform.FormatOnOff(bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1444 |
| 1390 | FormatOnOff | resolved | string Drilling.Common.Recipe.CScannerAxisTransform.FormatOnOff(bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1444 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatOnOff(transform.XFlip) |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatOnOff(transform.YFlip) |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatOnOff(transform.XyFlip) |
| 1390 | return | 호출자에게 값 또는 제어를 반환합니다: return $"X {FormatOnOff(transform.XFlip)} / " + $"Y {FormatOnOff(transform.YFlip)} / " + $"XY {FormatOnOff(transform.XyFlip)}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScannerOffsetToDesign` · L1393–1403

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1393–1403](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1393-L1403)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double X, double Y) Drilling.Common.Recipe.CScannerAxisTransform.ScannerOffsetToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | (double X, double Y) |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |
| offsetX | double | None | False /  |
| offsetY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1314–1314](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1314-L1314) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L33-L33) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:67–68](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Review/CManualInspectionCoordinateBridge.cs#L67-L68) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:2606–2606](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2606-L2606) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6021–6021](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6021-L6021) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7510–7510](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7510-L7510) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7514–7514](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7514-L7514) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7531–7531](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7531-L7531) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3779–3783](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3779-L3783) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3784–3788](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3784-L3788) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3826–3830](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3826-L3830) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3831–3835](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3831-L3835) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:4506–4506](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4506-L4506) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:4507–4507](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4507-L4507) | CScannerAxisTransform.ScannerOffsetToDesign | False |
| [tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/BulkFinalConsistencyCases.cs#L24-L24) | CScannerAxisTransform.ScannerOffsetToDesign | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1395 | Read | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1360 |
| 1402 | CShotCoordinatePlanBuilder.ReadDirection | resolved | double Drilling.Common.Recipe.CShotCoordinatePlanBuilder.ReadDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:552 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Read(parameters, headNo) |
| 1395 | local-declaration | 지역 변수를 선언합니다: var transform = Read(parameters, headNo); |
| 1395 | variable-initializer | 변수의 초기값을 지정합니다: transform = Read(parameters, headNo) |
| 1396 | if | 조건에 따라 분기합니다: if (transform.XFlip) |
| 1397 | assignment | 값을 대상에 대입합니다: offsetX = -offsetX |
| 1398 | if | 조건에 따라 분기합니다: if (transform.YFlip) |
| 1399 | assignment | 값을 대상에 대입합니다: offsetY = -offsetY |
| 1400 | if | 조건에 따라 분기합니다: if (transform.XyFlip) |
| 1401 | assignment | 값을 대상에 대입합니다: (offsetX, offsetY) = (offsetY, offsetX) |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.ReadDirection(parameters, -1.0, "STAGE_SCAN_DIRECTION_Y") |
| 1402 | return | 호출자에게 값 또는 제어를 반환합니다: return (offsetX, offsetY / CShotCoordinatePlanBuilder.ReadDirection(parameters, -1.0, "STAGE_SCAN_DIRECTION_Y")); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScannerOffsetToDesign"]
 N0["L1396 if"]
 M -->|포함| N0
 N1["L1398 if"]
 M -->|포함| N1
 N2["L1400 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadOnOff` · L1405–1408

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1405–1408](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1405-L1408)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CScannerAxisTransform.ReadOnOff(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | bool | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1364–1364](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1364-L1364) | ReadOnOff | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1364–1364](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1364-L1364) | ReadOnOff | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1364–1364](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1364-L1364) | ReadOnOff | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1407 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1407 | ParseOnOff | resolved | bool Drilling.Common.Recipe.CScannerAxisTransform.ParseOnOff(string?, bool, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1423 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseOnOff(value, defaultValue, key) |
| 1407 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameters.TryGetValue(key, out var value) ? ParseOnOff(value, defaultValue, key) : defaultValue |
| 1407 | return | 호출자에게 값 또는 제어를 반환합니다: return parameters.TryGetValue(key, out var value) ? ParseOnOff(value, defaultValue, key) : defaultValue; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadOnOff` · L1410–1421

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1410–1421](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1410-L1421)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CScannerAxisTransform.ReadOnOff(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, bool, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| defaultValue | bool | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1371–1371](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1371-L1371) | ReadOnOff | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1371–1371](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1371-L1371) | ReadOnOff | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1371–1371](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1371-L1371) | ReadOnOff | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1414 | setting.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1414 | setting.Name.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1416 | ParseOnOff | resolved | bool Drilling.Common.Recipe.CScannerAxisTransform.ParseOnOff(string?, bool, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1423 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1412 | foreach | 컬렉션 요소를 순회합니다: foreach (var setting in settings) |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: setting.Key.Equals(key, StringComparison.OrdinalIgnoreCase) |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: setting.Name.Equals(key, StringComparison.OrdinalIgnoreCase) |
| 1414 | if | 조건에 따라 분기합니다: if (setting.Key.Equals(key, StringComparison.OrdinalIgnoreCase) &#124;&#124; setting.Name.Equals(key, StringComparison.OrdinalIgnoreCase)) |
| 1416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseOnOff(setting.Value, defaultValue, key) |
| 1416 | return | 호출자에게 값 또는 제어를 반환합니다: return ParseOnOff(setting.Value, defaultValue, key); |
| 1420 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadOnOff"]
 N0["L1412 foreach"]
 M -->|포함| N0
 N1["L1414 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseOnOff` · L1423–1442

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1423–1442](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1423-L1442)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CScannerAxisTransform.ParseOnOff(string?, bool, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |
| defaultValue | bool | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1407–1407](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1407-L1407) | ParseOnOff | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1416–1416](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1416-L1416) | ParseOnOff | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1425 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1430 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1430 | value.Trim | resolved | string string.Trim() |
| 1441 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 1425 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(value)) |
| 1427 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1430 | local-declaration | 지역 변수를 선언합니다: var normalized = value.Trim().ToUpperInvariant(); |
| 1430 | variable-initializer | 변수의 초기값을 지정합니다: normalized = value.Trim().ToUpperInvariant() |
| 1431 | if | 조건에 따라 분기합니다: if (normalized is "ON" or "TRUE" or "1" or "YES") |
| 1433 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1436 | if | 조건에 따라 분기합니다: if (normalized is "OFF" or "FALSE" or "0" or "NO") |
| 1438 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Scanner axis flip setting {key} must be ON or OFF. Current value: {value}") |
| 1441 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Scanner axis flip setting {key} must be ON or OFF. Current value: {value}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ParseOnOff"]
 N0["L1425 if"]
 M -->|포함| N0
 N1["L1431 if"]
 M -->|포함| N1
 N2["L1436 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatOnOff` · L1444–1447

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1444–1447](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1444-L1447)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CScannerAxisTransform.FormatOnOff(bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:70853:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1390–1390](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1390-L1390) | FormatOnOff | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1390–1390](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1390-L1390) | FormatOnOff | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1390–1390](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1390-L1390) | FormatOnOff | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1446 | conditional-expression | 조건에 따라 결과식을 선택합니다: value ? "ON" : "OFF" |
| 1446 | return | 호출자에게 값 또는 제어를 반환합니다: return value ? "ON" : "OFF"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AlignOffsetX` · L1483–1483

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1483–1483](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1483-L1483)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetX |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AlignOffsetX` · L1483–1483

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1483–1483](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1483-L1483)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetX.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AlignOffsetX` · L1483–1483

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1483–1483](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1483-L1483)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetX.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AlignOffsetY` · L1484–1484

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1484–1484](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1484-L1484)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetY |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AlignOffsetY` · L1484–1484

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1484–1484](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1484-L1484)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetY.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AlignOffsetY` · L1484–1484

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1484–1484](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1484-L1484)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignOffsetY.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AlignScannerOffsetX` · L1485–1485

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1485–1485](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1485-L1485)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetX |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AlignScannerOffsetX` · L1485–1485

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1485–1485](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1485-L1485)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetX.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AlignScannerOffsetX` · L1485–1485

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1485–1485](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1485-L1485)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetX.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AlignScannerOffsetY` · L1486–1486

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1486–1486](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1486-L1486)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetY |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AlignScannerOffsetY` · L1486–1486

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1486–1486](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1486-L1486)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetY.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AlignScannerOffsetY` · L1486–1486

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1486–1486](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1486-L1486)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.AlignScannerOffsetY.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:75752:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReviewOffsetIsDesign` · L1508–1508

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1508–1508](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1508-L1508)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT.ReviewOffsetIsDesign |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:77127:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReviewOffsetIsDesign` · L1508–1508

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1508–1508](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1508-L1508)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT.ReviewOffsetIsDesign.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:77127:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReviewOffsetIsDesign` · L1508–1508

[Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1508–1508](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1508-L1508)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT.ReviewOffsetIsDesign.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:77127:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
