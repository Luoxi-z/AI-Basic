# 人工智能基础

本仓库收录课程平台 `AI_BASIC_V3` 模块的 17 道编程题（B01–B17），每题一个文件夹。下面列出各题的交付文件及其在实现任务中承担的部分。

| 题号 | 题目 | 交付文件 | 文件承担的任务 |
|---|---|---|---|
| 01 | 前馈神经网络实现 | `student.py`、`model.pt`、`平台评测结果.json` | 前者为平台模板补全版（4→16→8→3，两个 TODO）；`model.pt` 为对应结构导出的裸 state_dict，已提交并获平台评测 100 分；后者为平台评测记录 |
| 02 | 激活函数对比可视化 | `student.py` | 手写四种激活函数及梯度、数值校验与曲线可视化（本题无权重） |
| 03 | LeNet 手写数字识别 | `student.py`、`model.pt` | 前者实现 LeNet 与训练评估；后者为训练导出的权重 |
| 04 | 预训练目标检测模型推理 | `student.py` | 加载预训练 Faster R-CNN 完成推理、阈值过滤与结果导出（本题无权重） |
| 05 | 基础 RNN 实现 | `student.py`、`model.pt` | 前者实现循环层与分类层及训练；后者为训练导出的权重 |
| 06 | LSTM 文本生成 | `student.py`、`model.pt` | 前者实现字符级 LSTM、困惑度评估与采样生成；后者为训练导出的权重 |
| 07 | DCGAN 图像生成 | `student.py`、`model.pt` | 前者实现生成器、判别器与对抗训练；后者为训练导出的权重 |
| 08 | GAN 训练稳定性对比 | `student.py`、`model.pt` | 前者实现三种稳定化策略的训练与对比；后者为训练导出的权重 |
| 09 | Q-Learning 走迷宫 | `student.py`、`model.pt` | 前者实现 Q 表智能体与迷宫训练；后者为训练导出的 Q 表 |
| 10 | DQN CartPole | `student.py`、`model.pt` | 前者实现 DQN、经验回放与目标网络；后者为训练导出的权重 |
| 11 | GCN 节点分类 | `student.py`、`model.pt` | 前者实现图卷积层与两层 GCN；后者为训练导出的权重 |
| 12 | Transformer 编码器 | `student.py`、`model.pt` | 前者实现多头注意力与编码器层并完成分类训练；后者为训练导出的权重 |
| 13 | 多头注意力可视化 | `student.py` | 实现多头缩放点积注意力、权重可视化与数值校验（本题无权重） |
| 14 | PyTorch 训练流程与 TensorBoard | `student.py`、`model.pt` | 前者实现完整训练流程与 TensorBoard 记录；后者为训练导出的权重 |
| 15 | 数据增强对比 | `student.py`、`model.pt` | 前者实现训练集增强与两组对比训练；后者为训练导出的权重 |
| 16 | 经典 CNN 架构对比 | `student.py`、`model.pt` | 前者实现三种 CNN 架构与统一协议训练；后者为训练导出的权重 |
| 17 | 预训练 BERT 微调 | `student.py`、`model.pt` | 前者实现 BERT 分类头与微调流程；后者为训练导出的权重 |

每个文件夹中的 `REPORT.md` 是对应题目的实验报告，`题目描述.md` 是平台原题面，其余为题目自带的脚手架文件。第 2、4、13 题按题面不需要提交权重，故只有 `student.py`。第 17 题的权重约 438 MB，体积过大未随仓库分发，`第17题_预训练BERT微调/model.pt` 是一个说明文件，写明原因和重新训练命令（在本目录执行 `local_train_basic.py --problem B17`），按题面配置即可复现。其余题目中的 `model.pt` 由 Git LFS 跟踪，克隆后执行 `git lfs install && git lfs pull` 取真实权重。
