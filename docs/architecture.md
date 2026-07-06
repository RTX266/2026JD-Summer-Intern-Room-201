# 系统架构设计文档

> 本文档描述 CAD 图纸语义解析与数字孪生场景自动生成系统的整体架构设计。

---

## 1. 系统架构概览

```mermaid
flowchart TB
    subgraph 输入层
        A1[CAD 图纸<br/>PDF/PNG/JPG]
    end

    subgraph AI 推理层
        B1[设备图标检测<br/>YOLOv8]
        B2[文字标注提取<br/>PaddleOCR]
    end

    subgraph 数据处理层
        C1[检测后处理<br/>NMS + 过滤]
        C2[文字清洗<br/>正则匹配]
        C3[设备-编号关联<br/>空间距离匹配]
    end

    subgraph 坐标映射层
        D1[参考点提取]
        D2[仿射变换]
        D3[像素→世界坐标]
    end

    subgraph 场景生成层
        E1[Three.js 引擎]
        E2[模型加载器]
        E3[场景构建器]
    end

    subgraph 输出层
        F1[数字孪生场景<br/>可交互 3D 视图]
    end

    A1 --> B1
    A1 --> B2
    B1 --> C1
    B2 --> C2
    C1 --> C3
    C2 --> C3
    C3 --> D1
    D1 --> D2
    D2 --> D3
    D3 --> E1
    E1 --> E2
    E2 --> E3
    E3 --> F1
```

## 2. 模块详细设计

> 详见各 `src/` 子目录下的模块说明文档。
