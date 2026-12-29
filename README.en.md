# Arachimera

[简体中文](README.md) | [English](README.en.md)

Arachimera is a graphical neural network editor. Users can build computational graphs by dragging nodes and connecting ports, then train models, run inference, and import or export networks.

> **The project is not open source at this time.** This repository is used only to distribute a portable, single-file application; it does not contain the project source code.
>
> **Pre-release notice:** This software is currently in the **pre-release stage**. Features, the user interface, and file formats may continue to change.
>
> **Naming:** Arachimera is part of a larger project called **Arachneuro**. In some contexts, this software may also be referred to as **Arachneuro Graphical Network Editor**.

![Arachimera graphical neural network editor demonstration](docs/images/arachimera-demo.png)

## Download and Run

Download the latest `.exe` file from [Releases](https://github.com/OverevoStudio/Arachimera/releases). The application can be run directly without installation.

## Key Features

- **Visual computational graph editing**: Node search and categories, port connections, node configuration, undo, view zooming and panning, and node grouping and ungrouping.
- **Transformer construction**: Create a full Transformer, an Encoder only, or a Decoder only through a guided workflow. Configure layers, attention heads, hidden dimensions, normalization, FFN, Dropout, and positional encoding; the internal graph remains editable.
- **Sequence components**: Attention, LayerNorm, positional encoding, CLS, PMA, causal masks, matrix-to-sequence conversion, and sequence batch processing.
- **Training and inference**: Validation splitting, optimizer and learning-rate settings, loss functions, training epochs and batch modes, CPU/CUDA selection, and CUDA AMP mixed precision.
- **Model import and checkpoint resume**: Drag model files into the main window, or use the menus to import architectures, trained models, or training checkpoints.
- **Python model export**: Export a `.py` script and a matching `.pth` weight file. Exported scripts do not depend on the editor or PySide6.

## Quick Start

1. Drag nodes from the left panel and connect one node's output port to another node's input port.
2. Double-click a node to edit its configuration. Select multiple nodes and press `Ctrl+G` to group them or `Ctrl+Shift+G` to ungroup them.
3. In the training controls, configure the data file, input types, validation set, optimizer, loss function, and training parameters, then start training.
4. For inference, import an `.agnm` model containing trained weights. Use an `.agns` file when you want to inspect or modify the architecture.

## Example: 8-Point Trend Classification

The [`examples/trend-classification/`](examples/trend-classification/) directory contains a Transformer example using CLS and PMA to classify an eight-point numeric sequence as rising or falling:

- [`trend_8point_cls_pma_architecture.agns`](examples/trend-classification/trend_8point_cls_pma_architecture.agns): Architecture without weights, intended for inspection and modification.
- [`trend_8point_cls_pma_model.agnm`](examples/trend-classification/trend_8point_cls_pma_model.agnm): Trained model with weights, intended for direct inference.

See the [example guide](examples/trend-classification/README.en.md) for import instructions and runnable code.

## Input Convention

Nodes in a user graph operate on **individual samples**. Code input must be a list of samples, and every sample must be a tuple. A single-input sample must be written as `(data,)`; the trailing comma is required. Do not pass three-dimensional batch tensors or batched masks directly to the nodes.

The following example runs the included trend-classification model:

```python
outputs = trend([
    ([[1], [2], [3], [4], [5], [6], [7], [8]],),
    ([[8], [7], [6], [5], [4], [3], [2], [1]],),
])

scores = outputs[0][0].reshape(-1)
category = int(scores.argmax())  # 0 = rising, 1 = falling
```

The return value is always a list of results in the same order as the input samples. Each item preserves the computational graph's original output format.

## Model File Formats

| Format | Contents | Primary Use |
| --- | --- | --- |
| `.agns` | Network architecture without weights | Inspect or modify a network |
| `.agnm` | Architecture, trained weights, and training progress | Inference and continued training |
| `.agnc` | Weights, optimizer state, and training history | Resume from a checkpoint |

Exported Python models still require `torch` and `numpy`; models containing Python nodes may also require `dill`.
