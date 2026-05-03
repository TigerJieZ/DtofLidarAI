# DtofLidarAI 🎯

**基于 AI 的 DTOF 激光雷达信号特征训练与识别**

## 项目目标

利用深度学习/机器学习方法对 DTOF 激光雷达的回波信号进行特征提取与识别，主要包括：

- **膨胀信号强度预测** — 对回波信号的强度分布进行预测
- **膨胀信号范围预测** — 对回波信号的空间/时间范围进行回归
- **信号分类与识别** — 区分不同场景下的信号模式（多路径、噪声、目标回波等）
- **其他 DTOF 相关 AI 应用**

## 项目结构

```
DtofLidarAI/
├── data/               # 数据集存放
│   ├── raw/            # 原始采集数据
│   └── processed/      # 预处理后的数据
├── notebooks/          # Jupyter 分析/实验笔记
├── src/                # 源码
│   ├── models/         # 模型定义
│   ├── features/       # 特征工程
│   ├── train/          # 训练脚本
│   └── utils/          # 工具函数
├── configs/            # 配置文件
├── tests/              # 单元测试
├── outputs/            # 训练输出（模型权重、日志等）
│   ├── models/         # 保存的模型
│   └── logs/           # 训练日志
├── requirements.txt    # Python 依赖
├── setup.py            # 安装脚本
└── README.md
```

## 环境要求

- Python >= 3.8
- PyTorch / TensorFlow
- NumPy, SciPy
- Matplotlib, Seaborn
- scikit-learn

## 快速开始

```bash
# 克隆仓库
git clone https://github.com/TigerJieZ/DtofLidarAI.git
cd DtofLidarAI

# 安装依赖
pip install -r requirements.txt
```

## License

MIT
