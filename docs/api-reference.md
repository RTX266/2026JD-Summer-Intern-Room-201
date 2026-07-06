# API 参考文档

> 各模块对外暴露的接口规范。

---

## 检测模块 (`src/detection/`)

### `infer.py` — 模型推理引擎

| 函数 | 参数 | 返回 | 说明 |
|------|------|------|------|
| `load_model(model_path, device)` | 模型路径, 设备 | `Model` | 加载 YOLO 模型 |
| `detect(model, image)` | 模型, 图像(np.ndarray) | `List[Detection]` | 执行目标检测 |

### `postprocess.py` — 后处理

| 函数 | 说明 |
|------|------|
| `nms_filter(detections, iou_thresh)` | 非极大值抑制 |
| `confidence_filter(detections, threshold)` | 置信度过滤 |

---

## OCR 模块 (`src/ocr/`)

### `text_matcher.py` — 编号关联

| 函数 | 说明 |
|------|------|
| `match_device_text(detections, ocr_results)` | 空间距离匹配设备与文字 |

---

## 坐标映射 (`src/mapping/`)

### `coordinate_mapper.py`

| 函数 | 说明 |
|------|------|
| `pixel_to_world(pixel_xy, ref_points, scale)` | 像素 → 世界坐标 |

---

## 场景生成 (`src/generator/`)

### `scene_builder.js`

| 函数 | 说明 |
|------|------|
| `buildScene(deviceList, container)` | 构建完整三维场景 |
