# Arachimera

[简体中文](README.md) | [English](README.en.md)

Arachimera 是一款图形化神经网络编辑器。用户可以通过拖拽节点、连接端口构建计算图，并进行模型训练、推理以及网络导入导出。

> **项目暂不开源。** 本仓库仅用于发布可直接运行使用的单文件工具，不包含项目源代码。
>
> **预发布提醒：** 本软件目前仍处于**预发布阶段**，功能、界面与文件格式可能继续调整。
>
> **名称说明：** Arachimera 是另一个大型项目 **Arachneuro** 的组成部分。在某些情况下，本软件也可能称作 **Arachneuro Graphical Network Editor**。

![Arachimera 图形化神经网络编辑器演示](docs/images/arachimera-demo.png)

## 下载与运行

请前往 [Releases](https://github.com/OverevoStudio/Arachimera/releases) 下载最新发布的 `.exe` 文件。下载后可直接运行，无需安装。

## 核心功能

- **可视化计算图编辑**：支持节点搜索与分类、端口连线、节点配置、撤销、视图缩放和平移，以及节点打包与解包。
- **Transformer 构建**：可通过向导创建完整 Transformer、仅 Encoder 或仅 Decoder，并配置层数、注意力头数、隐藏维数、归一化方式、FFN、Dropout 和位置编码；内部结构仍可自由编辑。
- **常用序列组件**：提供 Attention、LayerNorm、位置编码、CLS、PMA、因果掩码、矩阵转序列和序列批处理等组件。
- **模型训练与推理**：支持验证集划分、优化器与学习率设置、损失函数、训练轮数和批量模式，并支持 CPU/CUDA 选择及 CUDA AMP 混合精度。
- **模型导入与断点续训**：可将模型文件直接拖入主窗口，也可通过菜单导入架构、模型或训练断点。
- **导出 Python 模型**：可导出 `.py` 脚本及同名 `.pth` 权重文件；导出的脚本不依赖编辑器或 PySide6。

## 快速上手

1. 从左侧节点栏拖入节点，并将一个节点的输出端口连接到另一个节点的输入端口。
2. 双击节点编辑配置；选中多个节点后，可使用 `Ctrl+G` 打包，使用 `Ctrl+Shift+G` 解包。
3. 在训练管理中设置数据文件、输入类型、验证集、优化器、损失函数和训练参数，然后开始训练。
4. 实际推理请导入包含权重的 `.agnm` 模型；需要查看或修改架构时可使用 `.agns` 文件。

## 示例：8 点趋势分类

[`examples/trend-classification/`](examples/trend-classification/) 提供了一个使用 CLS 和 PMA 的 Transformer 示例，用于识别 8 点数值序列的上升或下降趋势：

- [`trend_8point_cls_pma_architecture.agns`](examples/trend-classification/trend_8point_cls_pma_architecture.agns)：不含权重的网络架构，适合查看和修改。
- [`trend_8point_cls_pma_model.agnm`](examples/trend-classification/trend_8point_cls_pma_model.agnm)：包含训练后权重的模型，适合直接推理。

导入方法和运行代码见[示例说明](examples/trend-classification/README.md)。

## 输入规范

用户计算图中的节点按**单样本**工作。代码区输入必须是样本列表，并且每个样本必须是元组；单输入样本应写成 `(数据,)`，末尾逗号不能省略。不要直接向节点传入三维 batch 张量或批量掩码。

以下是附带趋势分类模型的代码运行示例：

```python
outputs = trend([
    ([[1], [2], [3], [4], [5], [6], [7], [8]],),
    ([[8], [7], [6], [5], [4], [3], [2], [1]],),
])

scores = outputs[0][0].reshape(-1)
category = int(scores.argmax())  # 0=上升，1=下降
```

返回值始终是结果列表，顺序与输入样本一致；每项保持计算图的原始输出格式。

## 模型文件

| 格式 | 内容 | 主要用途 |
| --- | --- | --- |
| `.agns` | 网络架构，不含权重 | 查看或修改网络 |
| `.agnm` | 架构、训练后权重和训练进度 | 推理、继续训练 |
| `.agnc` | 权重、优化器状态和训练历史 | 断点续训 |

导出的 Python 模型仍依赖 `torch` 和 `numpy`；包含 Python 节点时，可能还需要 `dill`。
