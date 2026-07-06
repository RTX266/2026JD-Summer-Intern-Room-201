# CAD图纸语义解析与数字孪生场景自动生成

> **CAD Drawing Semantic Parsing & Digital Twin Scene Auto-Generation based on Deep Learning**

## 📋 项目概述

当前数字孪生场景构建依赖人工阅读 CAD 图纸并手动配置设备坐标，耗时且易错。本项目利用 AI 视觉技术（目标检测 + OCR）自动识别 CAD 图纸中的设备图标、文字标注和位置坐标，并调用 Three.js 三维引擎 API 一键生成基础孪生场景，**将搭建时间从 2 天缩短至分钟级**。

### 核心能力

| 模块 | 技术栈 | 功能 |
|------|--------|------|
| 设备图标检测 | YOLO / Faster R-CNN | 自动识别 CAD 图纸中的设备图标与位置 |
| 文字标注提取 | PaddleOCR | 提取设备编号、房间名称等文字信息 |
| 坐标映射 | 仿射变换 / 比例尺算法 | 像素坐标 → 三维世界坐标 |
| 场景自动生成 | Three.js | 调用 3D 引擎 API 自动构建数字孪生场景 |

---

## 🏗️ 项目架构

```
2026JD-Summer-Intern-Room-201/
│
├── README.md                          # 项目主文档
├── .gitignore                         # Git 忽略规则
│
├── docs/                              # 📚 项目文档
│   ├── architecture.md                # 系统架构设计文档
│   ├── api-reference.md               # 模块 API 参考
│   └── deployment-guide.md            # 部署与运维指南
│
├── data/                              # 📊 数据模块
│   ├── raw/                           #   原始 CAD 图纸 (PDF/PNG/JPG)
│   ├── annotated/                     #   标注完成的图纸
│   ├── labels/                        #   标注标签文件 (YOLO/COCO 格式)
│   └── dataset.yaml                   #   数据集划分配置 (train/val/test)
│
├── models/                            # 🧠 模型模块
│   ├── detection/                     #   设备图标检测模型
│   │   ├── config/                    #     模型超参数配置
│   │   └── weights/                   #     训练权重 (不纳入版本控制)
│   ├── ocr/                           #   OCR 文字识别模型
│   │   └── config/                    #     PaddleOCR 配置
│   └── exported/                      #   导出模型 (ONNX/TorchScript)
│
├── src/                               # 💻 核心源代码
│   ├── detection/                     #   检测推理模块
│   │   ├── infer.py                   #     模型推理引擎
│   │   └── postprocess.py             #     NMS 后处理 & 结果过滤
│   │
│   ├── ocr/                           #   OCR 推理模块
│   │   ├── infer.py                   #     文字检测 + 识别
│   │   └── text_matcher.py            #     文字-设备编号关联匹配
│   │
│   ├── mapping/                       #   坐标映射模块
│   │   ├── coordinate_mapper.py       #     像素坐标 → 三维世界坐标
│   │   ├── scale_calculator.py        #     比例尺自动计算
│   │   └── reference_point.py         #     参考点管理与校准
│   │
│   ├── generator/                     #   场景生成模块 (Three.js)
│   │   ├── scene_builder.js           #     三维场景构建器
│   │   ├── model_loader.js            #     3D 设备模型加载 (GLTF/GLB)
│   │   ├── device_placer.js           #     设备实例化与放置
│   │   └── attribute_binder.js        #     属性面板绑定 (设备编号/参数)
│   │
│   └── pipeline/                      #   端到端流水线
│       ├── pipeline.py                #     主流水线编排器
│       └── validator.py               #     生成结果校验
│
├── scripts/                           # 🔧 工具脚本
│   ├── data_prepare.py                #   数据预处理 (PDF→图像, 增强)
│   ├── train_detection.py             #   训练设备检测模型
│   ├── run_pipeline.py                #   一键运行端到端流水线
│   └── evaluate.py                    #   模型评估 (mAP, Precision, Recall)
│
├── tests/                             # 🧪 测试
│   ├── unit/                          #   单元测试
│   ├── integration/                   #   集成测试
│   └── test_data/                     #   测试用样本数据
│
├── configs/                           # ⚙️ 全局配置
│   ├── default.yaml                   #   默认运行参数
│   ├── model_config.yaml              #   模型相关配置
│   └── mapping_config.yaml            #   坐标映射算法参数
│
├── deploy/                            # 🚀 部署
│   ├── Dockerfile                     #   服务端 Docker 镜像
│   ├── docker-compose.yml             #   多服务编排
│   └── requirements.txt               #   Python 依赖
│
└── demo/                              # 🎬 演示
    ├── frontend/                      #   Three.js 前端演示页面
    │   ├── index.html                 #     主页面
    │   ├── styles/                    #     CSS 样式
    │   └── js/                        #     前端交互逻辑
    └── samples/                       #   示例输入输出
        ├── input/                     #     示例 CAD 图纸
        └── output/                    #     生成的三维场景截图/录屏
```

---

## 🔄 数据流与端到端流程

```mermaid
flowchart LR
    A[📄 CAD 图纸输入<br/>PDF/PNG/JPG] --> B[🔍 设备图标检测<br/>YOLO / Faster R-CNN]
    A --> C[📝 文字标注提取<br/>PaddleOCR]
    
    B --> D{检测结果}
    C --> E{OCR 结果}
    
    D --> F[🔗 设备-编号关联<br/>text_matcher]
    E --> F
    
    F --> G[📐 坐标映射<br/>像素 → 三维世界坐标]
    
    G --> H[🎮 Three.js 场景生成]
    
    H --> I[🏭 输出: 数字孪生场景]
    
    style A fill:#e1f5fe
    style I fill:#c8e6c9
    style H fill:#fff3e0
```

### 流水线阶段说明

| 阶段 | 输入 | 处理 | 输出 |
|------|------|------|------|
| **1. 数据准备** | 原始 CAD 图纸 | PDF 光栅化、图像增强、格式统一 | 标准化图像 |
| **2. 设备检测** | 标准化图像 | YOLO 前向推理、NMS 后处理 | 设备边界框 + 类别 + 置信度 |
| **3. 文字提取** | 标准化图像 | PaddleOCR 检测 + 识别 | 文字内容 + 文本框坐标 |
| **4. 信息关联** | 检测框 + OCR 结果 | 空间距离匹配、编号规则对齐 | 设备-编号配对列表 |
| **5. 坐标映射** | 像素坐标 + 比例尺 | 仿射变换 / 参考点校准 | 三维世界坐标 (x, y, z) |
| **6. 场景生成** | 设备列表 + 3D 坐标 | Three.js API 批量实例化 | 可交互的数字孪生场景 |

---

## 🚀 快速开始

### 环境要求

| 组件 | 版本要求 | 用途 |
|------|----------|------|
| Python | ≥ 3.9 | 模型训练 / 推理 / 流水线 |
| PyTorch | ≥ 2.0 | 深度学习框架 |
| CUDA | ≥ 11.8 (GPU 训练) | GPU 加速 |
| Node.js | ≥ 18 LTS | Three.js 前端 |
| PaddleOCR | ≥ 2.7 | OCR 文字识别 |
| Ultralytics | ≥ 8.0 | YOLO 训练与推理 |

### 安装

```bash
# 1. 克隆仓库
git clone https://github.com/RTX266/2026JD-Summer-Intern-Room-201.git
cd 2026JD-Summer-Intern-Room-201

# 2. 创建 Python 虚拟环境
python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate

# 3. 安装 Python 依赖
pip install -r deploy/requirements.txt

# 4. 安装前端依赖 (可选, 用于演示)
cd demo/frontend
npm install
cd ../..
```

### 一键运行

```bash
# 端到端流水线：输入一张 CAD 图纸 → 输出三维场景 JSON
python scripts/run_pipeline.py \
    --input data/raw/sample_cad.png \
    --detection_model models/exported/yolo_device.pt \
    --output demo/samples/output/scene.json

# 启动 Three.js 前端查看生成结果
cd demo/frontend
npm run dev
```

---

## 📦 预期交付物

| 序号 | 交付物 | 说明 |
|------|--------|------|
| 1 | 标注数据集 | ≥ 50 张 CAD 图纸，含设备图标框 + 文字标签 |
| 2 | 设备检测模型 | YOLO 训练权重，验证集 mAP > 80% |
| 3 | 坐标映射脚本 | 像素坐标 → 三维世界坐标转换 |
| 4 | 场景生成脚本 | Three.js API 调用，批量实例化设备 |
| 5 | 端到端演示 | 输入新 CAD 图 → 自动输出三维场景 |
| 6 | 技术文档 | 架构设计、API 参考、部署指南 |

---

## 🗓️ 里程碑规划

| 阶段 | 时间 | 目标 |
|------|------|------|
| **Phase 1: 数据闭环** | 第 1-2 周 | 确定图纸来源，完成 30+ 张标注，搭建 GPU 训练环境 |
| **Phase 2: 模型训练** | 第 3-4 周 | 训练 YOLO 达到可用精度，跑通像素→三维坐标转换链路，OCR 提取设备编号 |
| **Phase 3: 联调产品化** | 第 5-6 周 | AI 识别接入 Three.js 场景生成，端到端自动构建，文档撰写与组内分享 |

---

## 🛠️ 技术栈

### 后端 (Python)

| 库 | 用途 |
|----|------|
| `ultralytics` | YOLOv8 训练 / 推理 |
| `paddleocr` | 文字检测与识别 |
| `opencv-python` | 图像预处理 |
| `numpy` | 坐标变换计算 |
| `pyyaml` | 配置文件解析 |
| `shapely` | 几何空间关系计算 |

### 前端 (JavaScript/Three.js)

| 库 | 用途 |
|----|------|
| `three` | 三维场景渲染引擎 |
| `three/examples/jsm/loaders/GLTFLoader` | 3D 模型加载 |
| `three/examples/jsm/controls/OrbitControls` | 场景交互控制 |

### 标注工具

- **LabelImg** / **Label Studio** — 目标检测标注
- **PPOCRLabel** — OCR 标注（PaddleOCR 配套）

---

## 📂 每个模块的详细职责

### `src/detection/` — 检测推理
- 加载训练好的 YOLO 模型
- 对输入图像执行前向推理
- NMS + 置信度阈值过滤
- 输出：`[{bbox, class, confidence}, ...]`

### `src/ocr/` — 文字提取
- PaddleOCR 检测 + 识别
- 文本框坐标归一化
- 设备编号正则匹配与清洗
- 输出：`[{text, bbox}, ...]`

### `src/mapping/` — 坐标映射
- 读取图纸参考点与比例尺
- 仿射变换矩阵计算
- 像素坐标 $(u, v)$ → 世界坐标 $(X, Y, Z)$
- 支持多点校准

### `src/generator/` — 场景生成
- 接收设备列表 + 三维坐标
- 从模型库加载对应 GLTF/GLB 模型
- 批量实例化并放置到场景中
- 绑定设备属性（编号、类型、参数）

### `src/pipeline/` — 流水线编排
- 串联上述全部模块
- 中间结果缓存与断点续跑
- 结果校验（坐标合理性、设备完整性）

---

## 🤝 贡献指南

1. Fork 本仓库
2. 基于 `main` 分支创建特性分支：`git checkout -b feature/xxx`
3. 提交前运行测试：`pytest tests/`
4. 提交 Pull Request 并描述改动

---

## 📄 项目说明

本项目为**西安交通大学 2026 暑期实习项目**，旨在通过 AI 视觉技术实现 CAD 图纸的智能解析与数字孪生场景的自动生成。

---

## 📮 联系方式

如有问题，请通过 GitHub Issue 或项目仓库联系。

> 🏷️ **关键词**: Digital Twin, CAD Parsing, Object Detection, YOLO, PaddleOCR, Three.js, Scene Generation, XJTU
