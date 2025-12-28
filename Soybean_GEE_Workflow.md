# 兴安盟大豆地块提取（GEE JavaScript 全流程）

本文档给出可直接在 Google Earth Engine Code Editor 运行的 JavaScript 代码，以及每个步骤说明、常见报错排查与参数清单。请将本文复制到 Code Editor（或粘贴为 `script.js`）后，将“需要填写的参数”部分按实际资产路径/时间修改即可。

## 需要填写的参数
- `aoi`：兴安盟行政范围几何。示例使用 FAO GAUL 二级行政区过滤中国兴安盟，可替换为自有矢量资产：`var aoi = ee.FeatureCollection('users/xxx/xingan_boundary');`
- 正样本资产：`users/xxx/soybean_2025_polygons`（今年大豆地块）。
- 生长季时间：示例 `startDate = '2025-05-01'`, `endDate = '2025-10-15'`。
- 负样本数量：`negativeCount`（默认接近正样本点数）。
- 形态学/最小斑块阈值：`minPatchPixels = 50`（约 0.5 ha）；距离缓冲 `negBuffer = 60` m；内缩缓冲 `shrinkBuffer = -10` m。
- 导出：修改 `driveFolder` 或改为 `Export.asset`。

## 完整 GEE JavaScript 代码（可运行）
```javascript
// ============ 参数区（请按需修改） ============
var startDate = '2025-05-01';
var endDate   = '2025-10-15';
var posAsset  = 'users/xxx/soybean_2025_polygons'; // 正样本大豆矢量
var negBuffer = 60;   // 负样本与正样本的安全距离（米）
var shrinkBuffer = -10; // 正样本向内收缩，避免边界混合
var minPatchPixels = 50; // 10m 分辨率下约 0.5 ha 的像元数
var seed = 2025;
var driveFolder = 'GEE_Exports';

// ============ 研究区（示例：FAO GAUL 兴安盟） ============
var chinaL2 = ee.FeatureCollection('FAO/GAUL/2015/level2');
var aoi = chinaL2.filter(ee.Filter.eq('ADM1_NAME', 'Nei Mongol'))
                .filter(ee.Filter.stringContains('ADM2_NAME', "Xing an"))
                .geometry();
Map.centerObject(aoi, 7);

// ============ 样本处理：正样本收缩、负样本构建 ============
var soyPolygons = ee.FeatureCollection(posAsset);
var soyInner = soyPolygons.map(function(f){
  return f.buffer(shrinkBuffer).copyProperties(f);
}).filter(ee.Filter.notNull(['system:index']));

// 基于 ESA WorldCover Cropland 作为耕地掩膜（减少草地/林地干扰）
var worldcover = ee.Image('ESA/WorldCover/v200/2023');
var cropland = worldcover.eq(40).selfMask();

// 负样本区域：耕地 ∩ AOI，去掉正样本缓冲区及邻域
var exclusion = soyInner.buffer(negBuffer);
var negArea = cropland.updateMask(cropland)
  .clip(aoi)
  .updateMask(exclusion.not());

// 生成负样本随机点
var posCount = soyInner.size();
var negativeCount = posCount;
var negPoints = negArea.stratifiedSample({
  numPoints: negativeCount,
  classBand: 'classification', // 无该 band 时设置为 null 自动随机
  region: aoi,
  geometries: true,
  seed: seed
});

// 给正样本打标签 1，负样本 0
var posPoints = soyInner.map(function(f){
  return f.set({'class': 1});
}).map(function(f){
  return f.setGeometry(f.geometry().centroid());
});

var negPointsLabeled = negPoints.map(function(f){
  return ee.Feature(f.geometry(), {'class': 0});
});

var samplesAll = posPoints.merge(negPointsLabeled);

// ============ Sentinel-2 预处理与指数 ============
function maskS2clouds(image) {
  var qa = image.select('QA60');
  var cloudBitMask = 1 << 10;
  var cirrusBitMask = 1 << 11;
  var mask = qa.bitwiseAnd(cloudBitMask).eq(0)
               .and(qa.bitwiseAnd(cirrusBitMask).eq(0));
  return image.updateMask(mask)
              .copyProperties(image, ['system:time_start']);
}

var s2 = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED')
  .filterDate(startDate, endDate)
  .filterBounds(aoi)
  .map(maskS2clouds)
  .map(function(img){
    return img.divide(10000);
  });

// 月度 median 合成
var months = ee.List.sequence(5, 10);
var s2Monthly = ee.ImageCollection(
  months.map(function(m){
    var start = ee.Date.fromYMD(ee.Number(startDate.split('-')[0]), m, 1);
    var end = start.advance(1, 'month');
    var comp = s2.filterDate(start, end).median();
    return comp.set('month', m);
  })
).map(function(img){
  var ndvi = img.normalizedDifference(['B8','B4']).rename('NDVI');
  var evi = img.expression(
    '2.5*((NIR-RED)/(NIR+6*RED-7.5*BLUE+1))',
    {
      'NIR': img.select('B8'),
      'RED': img.select('B4'),
      'BLUE': img.select('B2')
    }).rename('EVI');
  var ndwi = img.normalizedDifference(['B3','B8']).rename('NDWI');
  var rendvi = img.normalizedDifference(['B8A','B5']).rename('RENDVI');
  return img.addBands([ndvi, evi, ndwi, rendvi])
    .select(['B2','B3','B4','B5','B6','B7','B8','B8A','B11','B12','NDVI','EVI','NDWI','RENDVI'])
    .rename(function(){
      var bands = ['B2','B3','B4','B5','B6','B7','B8','B8A','B11','B12','NDVI','EVI','NDWI','RENDVI'];
      return bands.map(function(b){return b + '_M' + img.get('month');});
    }());
});

var s2Stack = s2Monthly.toBands();

// ============ Sentinel-1 特征 ============
var s1 = ee.ImageCollection('COPERNICUS/S1_GRD')
  .filterBounds(aoi)
  .filterDate(startDate, endDate)
  .filter(ee.Filter.eq('instrumentMode', 'IW'))
  .filter(ee.Filter.eq('orbitProperties_pass', 'ASCENDING'))
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VV'))
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
  .map(function(img){
    var vv = img.select('VV');
    var vh = img.select('VH');
    var ratio = vv.divide(vh).rename('VVVH');
    return img.addBands(ratio);
  });

var s1Med = s1.median().select(['VV','VH','VVVH']).rename(['VV_med','VH_med','VVVH_med']);
var s1Max = s1.max().select(['VV','VH','VVVH']).rename(['VV_max','VH_max','VVVH_max']);
var s1Min = s1.min().select(['VV','VH','VVVH']).rename(['VV_min','VH_min','VVVH_min']);
var s1Stack = s1Med.addBands(s1Max).addBands(s1Min);

// ============ 合成特征栈 ============
var featureStack = s2Stack.addBands(s1Stack).clip(aoi);

// ============ 样本点化、分层 ============
var samples = featureStack.sampleRegions({
  collection: samplesAll,
  properties: ['class'],
  scale: 10,
  geometries: true,
  tileScale: 4
});

// 按地块切分训练/验证，避免同一地块泄漏
var samplesWithSplit = samples.map(function(f){
  var rnd = ee.Number.parse(f.id()).mod(1000000).divide(1000000); // 稳定随机
  var split = rnd.lt(0.7) ? 'train' : 'valid';
  return f.set('split', split);
});

var train = samplesWithSplit.filter(ee.Filter.eq('split', 'train'));
var valid = samplesWithSplit.filter(ee.Filter.eq('split', 'valid'));

// ============ 模型 1：随机森林 ============
var rf = ee.Classifier.smileRandomForest({
  numberOfTrees: 200,
  variablesPerSplit: 6,
  minLeafPopulation: 5,
  bagFraction: 0.7,
  seed: seed
});
var rfTrained = rf.train({
  features: train,
  classProperty: 'class',
  inputProperties: featureStack.bandNames()
});
var rfValid = valid.classify(rfTrained);
var rfConfusion = rfValid.errorMatrix('class', 'classification');
print('RF confusion', rfConfusion);
print('RF Overall Accuracy', rfConfusion.accuracy());
print('RF Kappa', rfConfusion.kappa());
var rfPrecision = rfConfusion.precision();
var rfRecall = rfConfusion.recall();
var rfF1 = rfPrecision.multiply(rfRecall).multiply(2).divide(rfPrecision.add(rfRecall));
print('RF Precision', rfPrecision);
print('RF Recall', rfRecall);
print('RF F1', rfF1);

// ============ 模型 2：SVM (RBF) ============
var svm = ee.Classifier.libsvm({
  kernelType: 'RBF',
  gamma: 0.1,
  cost: 10,
  shrinking: true, seed: seed
});
var svmTrained = svm.train({
  features: train,
  classProperty: 'class',
  inputProperties: featureStack.bandNames()
});
var svmValid = valid.classify(svmTrained);
var svmConfusion = svmValid.errorMatrix('class', 'classification');
print('SVM confusion', svmConfusion);
print('SVM Overall Accuracy', svmConfusion.accuracy());
print('SVM Kappa', svmConfusion.kappa());
var svmPrecision = svmConfusion.precision();
var svmRecall = svmConfusion.recall();
var svmF1 = svmPrecision.multiply(svmRecall).multiply(2).divide(svmPrecision.add(svmRecall));
print('SVM Precision', svmPrecision);
print('SVM Recall', svmRecall);
print('SVM F1', svmF1);

// 推荐模型（示例：若 RF F1 >= SVM F1 选 RF）
var useRF = rfF1.gte(svmF1);
var bestClassifier = ee.Algorithms.If(useRF, rfTrained, svmTrained);
print('Use RF?', useRF);

// ============ 推理并生成概率 ============
var best = ee.Classifier(bestClassifier).setOutputMode('PROBABILITY');
var probImg = featureStack.classify(best);
var soyProb = probImg.rename('soy_prob');
var soyMask = soyProb.gte(0.5);

// 形态学 + 最小斑块
var cleaned = soyMask.focal_mode(1).focal_max(1).focal_min(1);
var connected = cleaned.connectedPixelCount(8).gte(minPatchPixels);
var soyBinary = cleaned.updateMask(connected);

// 矢量化，计算面积与置信度（像元概率均值）
var soyVectors = soyBinary.addBands(soyProb).reduceToVectors({
  geometry: aoi,
  scale: 10,
  geometryType: 'polygon',
  labelProperty: 'soybean',
  reducer: ee.Reducer.mean(),
  maxPixels: 1e13
}).map(function(f){
  var area_ha = f.geometry().area().divide(10000);
  return f.set({
    'soybean': 1,
    'area_ha': area_ha,
    'prob_mean': f.get('mean')
  });
});

// 县级面积统计（GAUL level2）
var counties = chinaL2.filterBounds(aoi).filter(ee.Filter.eq('ADM1_NAME', 'Nei Mongol'))
  .filter(ee.Filter.stringContains('ADM2_NAME', "Xing an"));
var areaByCounty = soyBinary.multiply(ee.Image.pixelArea()).divide(10000)
  .reduceRegions({
    collection: counties,
    reducer: ee.Reducer.sum(),
    scale: 10,
    tileScale: 4
  }).select(['ADM2_NAME','sum']);

print('Area by county (ha)', areaByCounty);

// 可视化
var s2Vis = {bands:['B8_M7','B4_M7','B3_M7'], min:0, max:0.4};
Map.addLayer(s2Stack, s2Vis, 'Sentinel-2 Jul RGB');
Map.addLayer(soyProb, {min:0, max:1, palette:['blue','yellow','red']}, 'Soybean Probability');
Map.addLayer(soyBinary.updateMask(soyBinary), {palette:['00ff00']}, 'Soybean Binary');
Map.addLayer(soyVectors, {color:'red'}, 'Soybean Polygons');

// 导出栅格
Export.image.toDrive({
  image: soyBinary.toByte(),
  description: 'soybean_binary',
  folder: driveFolder,
  region: aoi,
  scale: 10,
  maxPixels: 1e13
});

Export.image.toDrive({
  image: soyProb,
  description: 'soybean_probability',
  folder: driveFolder,
  region: aoi,
  scale: 10,
  maxPixels: 1e13
});

// 导出矢量
Export.table.toDrive({
  collection: soyVectors,
  description: 'soybean_polygons',
  fileFormat: 'SHP',
  folder: driveFolder
});

// 导出按县统计
Export.table.toDrive({
  collection: areaByCounty,
  description: 'soybean_area_by_county',
  fileFormat: 'CSV',
  folder: driveFolder
});
```

## 步骤说明
1. **研究区与数据**：使用 GAUL 行政区获取兴安盟，可替换为自有 AOI。时间窗口对应 2025 生长季。
2. **正样本内缩**：`buffer(-10)` 去除边缘混合像元。
3. **负样本**：
   - 以 ESA WorldCover Cropland 作为耕地掩膜，排除正样本及其 60m 缓冲区；
   - `stratifiedSample` 随机生成与正样本数量近似的负样本点。
4. **影像特征**：
   - Sentinel-2：月度 median 合成，计算 NDVI/EVI/NDWI/RENDVI，保留 B2/B3/B4/B5/B6/B7/B8/B8A/B11/B12；
   - Sentinel-1：VV/VH/VVVH，统计中值、最大、最小；
   - 组合成单一特征栈。
5. **样本点化与划分**：`sampleRegions` scale=10；基于 feature id 稳定随机分割 70/30，避免地块泄漏。
6. **模型**：训练 RF 与 SVM，输出混淆矩阵、OA、Kappa、Precision/Recall/F1；按 F1 选择最佳模型并输出概率。
7. **后处理**：概率阈值 0.5，形态学滤波 + 连通域去除 <0.5ha 小斑块；矢量化并计算面积和平均概率。
8. **统计**：按旗县汇总面积（ha）；可导出 CSV。
9. **导出**：提供栅格、概率图、矢量、多表导出示例；如需导出到 Assets，将 `Export.image.toAsset` 等效替换。

## 常见报错与排查
- **云掩膜不干净**：可叠加 `S2_CLOUD_PROBABILITY` 并使用 `ee.Algorithms.Landsat.simpleCloudScore` 类似阈值；或提高月度合成最小观测数。
- **样本不平衡/空间自相关**：
  - 使用 `negativeCount = posCount` 保持平衡；
  - 通过地块级随机分割（按 id）避免同一地块进入训练和验证。
- **训练/验证泄漏**：确保在矢量地块层面分割（已通过 id 随机实现）。
- **maxPixels/内存超限**：导出/计算时设置 `maxPixels: 1e13`，必要时分区导出或用 `tileScale` 提高并行度。
- **矢量化过于复杂**：在矢量化前提升 `minPatchPixels`，或对矢量 `simplify(10)` 后导出；大区域可分块按县导出。
- **SVM 训练慢或失败**：减少输入特征（删除部分月份），或改用 Gradient Tree Boosting (`smileGradientTreeBoost`) 作为备选。
- **WorldCover 不更新**：若当年耕地变化大，可用 GlobeLand30 或自有耕地掩膜替换。

## 负样本构建的 3 种稳妥方案与风险
1. **耕地掩膜 + 缓冲排除（已在代码中实现）**：在耕地区域随机采样，排除大豆缓冲区 60m。风险：若耕地掩膜质量差或大豆漏标，会采到混合样本。
2. **距离随机采样（不限地类）**：在 AOI 内随机点，距离正样本 >100m；适合缺少耕地掩膜时。风险：会包含林地/水体，与大豆光谱差异大，模型可能学习“耕地 vs 非耕地”而非大豆 vs 其他作物。
3. **已有年度土地覆被/作物图差异法**：利用上年度大豆分布或作物图，取非大豆类别或非耕地区域作为负样本。风险：年代不同导致标签偏移，需要保证年份接近且区域覆盖一致。

## 可选先验约束
如已有地块矢量，可在矢量化后按“地块内大豆像元占比 > 0.6”重新筛选：
```javascript
var soyPrior = soyVectors.map(function(f){
  var mask = soyBinary.clip(f.geometry());
  var cover = mask.reduceRegion({reducer: ee.Reducer.mean(), geometry: f.geometry(), scale: 10});
  return f.set('cover_ratio', cover.get('classification'));
}).filter(ee.Filter.gte('cover_ratio', 0.6));
```

按需替换 `soyVectors` 即可。
