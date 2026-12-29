# 8 点趋势分类示例（CLS + PMA）

[简体中文](README.md) | [English](README.en.md)

此示例使用包含 CLS 和 PMA 的 Transformer，对 8 点数值序列进行上升或下降趋势分类。类别 `0` 表示上升，类别 `1` 表示下降。

## 示例文件

| 文件 | 内容 | 适用场景 |
| --- | --- | --- |
| [trend_8point_cls_pma_architecture.agns](trend_8point_cls_pma_architecture.agns) | 网络架构，不含权重 | 查看或修改 CLS、PMA 及其他内部节点 |
| [trend_8point_cls_pma_model.agnm](trend_8point_cls_pma_model.agnm) | 架构、训练后权重和训练进度 | 直接进行推理或继续训练 |

## 导入与使用

- **直接推理**：将 `.agnm` 文件拖入 Arachimera 主窗口，或通过菜单选择导入模型。
- **修改架构**：导入 `.agns` 文件。该文件不包含权重，修改后需要训练模型才能获得有意义的预测结果。
- **下载文件**：点击上表中的文件名，再在 GitHub 文件页面选择下载原始文件。

## 代码运行示例

代码区输入必须是样本列表，每个样本必须是元组。此模型只有一个输入，因此每个样本末尾的逗号不能省略：

```python
outputs = trend([
    ([[1], [2], [3], [4], [5], [6], [7], [8]],),
    ([[8], [7], [6], [5], [4], [3], [2], [1]],),
])

scores = outputs[0][0].reshape(-1)
category = int(scores.argmax())  # 0=上升，1=下降
```

返回值始终是结果列表，顺序与输入样本一致。不要直接传入三维 batch 张量或批量掩码。
