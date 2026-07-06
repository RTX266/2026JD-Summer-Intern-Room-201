# 部署与运维指南

## 环境准备

### 1. GPU 训练环境

- NVIDIA 驱动 ≥ 525
- CUDA ≥ 11.8
- cuDNN ≥ 8.9

### 2. Python 环境

```bash
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
pip install -r deploy/requirements.txt
```

### 3. 前端环境

```bash
cd demo/frontend
npm install
```

## Docker 部署

```bash
# 构建镜像
docker build -t cad-twin-parser -f deploy/Dockerfile .

# 启动服务
docker-compose -f deploy/docker-compose.yml up -d
```

## 模型部署

1. 将训练好的模型导出为 ONNX 格式
2. 放置于 `models/exported/` 目录
3. 更新 `configs/default.yaml` 中的模型路径
