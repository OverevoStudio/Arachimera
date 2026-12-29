# 8-Point Trend Classification Example (CLS + PMA)

[简体中文](README.md) | [English](README.en.md)

This example uses a Transformer with CLS and PMA to classify an eight-point numeric sequence as rising or falling. Category `0` means rising; category `1` means falling.

## Example Files

| File | Contents | Intended Use |
| --- | --- | --- |
| [trend_8point_cls_pma_architecture.agns](trend_8point_cls_pma_architecture.agns) | Network architecture without weights | Inspect or modify CLS, PMA, and other internal nodes |
| [trend_8point_cls_pma_model.agnm](trend_8point_cls_pma_model.agnm) | Architecture, trained weights, and training progress | Run inference directly or continue training |

## Import and Use

- **For direct inference**: Drag the `.agnm` file into the Arachimera main window, or use the model-import menu.
- **To modify the architecture**: Import the `.agns` file. It contains no weights, so the modified model must be trained before it can produce meaningful predictions.
- **To download a file**: Select a filename in the table above, then download the raw file from the GitHub file page.

## Code Example

Code input must be a list of samples, and every sample must be a tuple. This model has one input, so the trailing comma in each sample is required:

```python
outputs = trend([
    ([[1], [2], [3], [4], [5], [6], [7], [8]],),
    ([[8], [7], [6], [5], [4], [3], [2], [1]],),
])

scores = outputs[0][0].reshape(-1)
category = int(scores.argmax())  # 0 = rising, 1 = falling
```

The return value is always a list of results in the same order as the input samples. Do not pass three-dimensional batch tensors or batched masks directly.
