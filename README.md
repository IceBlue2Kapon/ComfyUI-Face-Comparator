# ComfyUI-Face-Comparator

A custom node for [ComfyUI](https://github.com/comfyanonymous/ComfyUI) that compares two faces using [InsightFace](https://github.com/deepinsight/insightface).

## Features

- Detects faces in two input images
- Extracts facial embeddings using InsightFace
- Computes cosine similarity between embeddings
- Returns similarity score and boolean match result
- GPU-accelerated via ONNXRuntime

## Installation

Clone this repository into your `ComfyUI/custom_nodes/` directory:

```bash
git clone https://github.com/fr0nky0ng/ComfyUI-Face-Comparator.git