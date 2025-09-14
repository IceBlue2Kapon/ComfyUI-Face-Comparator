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
git clone https://github.com/IceBlue2Kapon/ComfyUI-Face-Comparator.git
```

## Usage

After installing, restart ComfyUI.  
You’ll find the “Face Comparator” node under the custom nodes section.  
Connect two image inputs and run the workflow to receive a similarity score and match result.

## Requirements

- Python ≥ 3.10  
- ONNXRuntime  
- InsightFace  
- ComfyUI (latest version recommended)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
