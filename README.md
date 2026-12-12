# MicroAI - Intelligent Image Annotation Assistant

> **Version**: 0.1
> **Release Date**: 2026-09-05
> **Developer**: QTecLab
> **System Requirements**: Windows 10 / 11, NVIDIA GPU (CUDA 13.0 supported)

---

## 📌 Introduction

**MicroAI** is an intelligent image annotation and training assistant designed for the computer vision domain. It integrates cutting-edge open-source vision foundation models including SAM2, DINOv3, and SigLIP2, supporting multiple annotation modes ranging from fully manual to fully automatic. It helps users efficiently complete object detection, cropping, classification, and clustering tasks in images.

Whether you are a data annotation engineer, CV researcher, or AI developer, MicroAI can significantly improve your data preparation efficiency.

---

## ✨ Core Features

### 🔍 Multi-Mode Object Detection

- **Pure Manual Annotation**: Fully user-controlled, precisely bounding every target
- **Semi-Automatic Annotation**: AI-assisted recommendations with human review and correction, balancing efficiency and accuracy
- **Fully Automatic Batch Detection**: One-click processing of entire datasets, automatically completing detection of all targets

### ✂️ Automatic Cropping and Saving

After detection, each target is automatically cropped from the original image and saved independently, facilitating subsequent dataset construction and model training.

### 🧬 Intelligent Prototype Discovery and Clustering

Based on the visual representation capabilities of **DINOv3** and **SigLIP2**, combined with the **HDBSCAN** clustering algorithm:

- **Automated Prototype Discovery**: No human intervention required; automatically discovers potential category prototypes in data
- **Automated Clustering**: Automatically groups similar targets for quick understanding of data distribution
- **User-Defined Prototype Mode**: Users define reference prototypes, and the system automatically completes image classification

### 🎯 YOLO Model Auto-Training (Optional)

In conjunction with the **Ultralytics YOLO** framework (requires local deployment by user), implemented via CLI calls:

- Automatic export of annotation data to YOLO format
- One-click trigger of YOLO model training pipeline
- Seamless integration with object detection model development pipeline

> ⚠️ **Note**: The YOLO feature requires users to complete local deployment of Ultralytics YOLO themselves.

### 📝 Automated Image Captioning (Optional)

For pure manual annotation scenarios, supports automatic generation of image text descriptions based on multimodal large models:

- Supports **LLaVA** model (deployed via Ollama)
- Supports **Qwen-2.5-VL** model (deployed via Ollama)
- Automatically generates high-quality text annotations for annotated data, facilitating multimodal dataset construction

> ⚠️ **Note**: This feature requires users to install [Ollama](https://ollama.com/) and pull the LLaVA or Qwen-2.5-VL model.

---

## 🖥️ System Requirements

| Item | Minimum Requirements |
| --- | --- |
| OS | Windows 10 / Windows 11 (64-bit) |
| GPU | NVIDIA discrete GPU (CUDA 13.0 supported) |
| CUDA | **CUDA 13.0** |
| cuDNN | **cuDNN 9.16.0** |
| TensorRT | **TensorRT-10.16.1.11** (CUDA 13.0 compatible) |
| VRAM | Recommended **4GB or above** (8GB preferred) |
| RAM | Recommended 16GB or above |
| Disk Space | Recommended 20GB+ depending on model and dataset size |

> 💡 **Tip**: The software includes built-in large models such as SAM2, DINOv3, and SigLIP2. They will be automatically loaded on first run; please ensure sufficient VRAM. **TensorRT engine conversion must be completed before use (see installation steps).**

---

## 📥 Download and Installation

### Download Method

**1. Download the software package**

Please go to the GitHub Releases page of the project to download the latest software package:

- **GitHub Releases**: [https://github.com/QTecLab/Micro-AI/releases](https://github.com/QTecLab/Micro-AI/releases)

> If the repository address changes, please refer to the GitHub link on the project homepage: [https://github.com/QTecLab/Micro-AI](https://github.com/QTecLab/Micro-AI).

**2. Download the model files**

The software involves multiple ONNX and TensorRT Engine model files. Please download the model files from ModelScope:

- **ModelScope**: [https://www.modelscope.cn/qf15210590688/MicroAI.git](https://www.modelscope.cn/qf15210590688/MicroAI.git)

You can download via Git:

```bash
git clone https://www.modelscope.cn/qf15210590688/MicroAI.git
```

Or download the model package from the ModelScope page.

### Installation and Preparation Steps

1. Download the software package from **GitHub Releases** and extract it to any directory. It is recommended to use a path without Chinese characters or spaces.

2. **Place the model files into the installation directory**:

   - After the first installation, the model folders in the installation directory are empty.
   - Extract the downloaded model package, and copy or merge the folders with the same names into the MicroAI installation directory.
   - For example, place/merge the downloaded model folders such as `sam_model/`, `dino_model/`, `siglip_model/`, `yolo_model/`, etc. into the corresponding same-named folders under the installation directory.
   - If the downloaded model package has the same directory structure as the installation directory, you can directly merge it into the MicroAI root directory.

3. **Install required NVIDIA components** (if not already installed):

   - [CUDA 13.0](https://developer.nvidia.com/cuda-downloads)
   - [cuDNN 9.16.0](https://developer.nvidia.com/cudnn) (NVIDIA account registration required)
   - [TensorRT-10.16.1.11](https://developer.nvidia.com/tensorrt) (ensure version supports CUDA 13.0)

4. **Prepare SAM2 TensorRT Engine files**:

   - If the downloaded model package already contains `.engine` files, you can use them directly.
   - If only ONNX files are provided, navigate to the `sam_model\everything` folder in the installation directory, and confirm the presence of `sam2.1_hiera_large_encoder.onnx` and `decoder.onnx` files.
   - Use the `trtexec` tool or Python API provided by TensorRT to convert these two ONNX files to `.engine` files (please refer to TensorRT official documentation for specific commands).
   - After conversion, place the generated engine files back in the same directory, or place them according to the software's default path.

5. Run `MicroAI.exe` in the directory and wait for initialization to complete.

> 📦 **Portable Software**: No installation required; extract and use. To uninstall, simply delete the folder.

---

## 🚀 Quick Start

### 1. Startup and Initialization Settings

Double-click `MicroAI.exe`, and the **initialization settings window** will pop up first:

- If you have installed [Ollama](https://ollama.com/) and wish to use LLaVA or Qwen-2.5-VL to generate image descriptions in **pure manual annotation mode**, please check **"Start Ollama Service"**.
- Otherwise, leave it unchecked and click **OK** to continue.

### 2. GPU Environment Check

After clicking OK, the software will automatically detect whether the GPU hardware and CUDA environment meet the requirements. If passed, click "OK" to continue.

### 3. Load Models

The program will begin loading the built-in SAM2, DINOv3, SigLIP2, and other models. This process may take several minutes; please be patient. After loading is complete, the main interface will appear.

### 4. Import Images and Annotate

- Annotation Modes:
- **Fully Automatic Mode**: Click "Auto DeepLearning -> AutoPipline", and in the AutoPipline page click "File" to select the image folder. Set parameters for SAM, Representation, and YOLO. Click "Run" in the menu bar to run the corresponding modules to complete analysis.
- **Semi-Automatic Mode**: Click "File -> Open" to open the image to be analyzed, click "Label -> Object Detection -> Label Everything", select the SAM model, wait a moment, and all potential targets in the image will be annotated. Supports human review, adding and deleting annotations.
- **Manual Mode**: Click "File -> Open" to open the image to be analyzed, directly box-select regions of interest in the image, and use the corresponding modules in the right control panel to perform category labeling, image text description generation, SAM binary mask, DINOv3/SigLIP2 feature extraction, morphological feature extraction, etc. After the above operations, click "Save" to save the annotation results.

### 5. Export Results

Supports exporting to YOLO format, as well as cropped target image sets.

---

## 📁 Project Structure

```text
MicroAI/
├── MicroAI.exe                      # Main program
├── linear_probe.exe                 # Auxiliary tool
├── PrototypeDiscovery.exe           # Prototype discovery tool
├── sam_model/                       # SAM2 models (ONNX and Engine)
│   ├── everything/                  # Large model (pre-built Engine included)
│   │   ├── sam2.1_hiera_large_encoder.onnx
│   │   ├── sam2.1_hiera_large_encoder.engine
│   │   ├── decoder.onnx
│   │   └── decoder.engine
│   ├── base/                        # Base model ONNX
│   │   ├── sam2.1_hiera_base_plus_encoder.onnx
│   │   └── decoder.onnx
│   ├── large/                       # Large model ONNX (another version)
│   │   ├── sam2.1_hiera_l_encoder.onnx
│   │   └── decoder.onnx
│   ├── small/                       # Small model ONNX
│   │   ├── sam2.1_hiera_small_encoder.onnx
│   │   └── decoder.onnx
│   └── tiny/                        # Tiny model ONNX
│       ├── sam2.1_hiera_tiny_encoder.onnx
│       └── decoder.onnx
├── dino_model/                      # DINOv3 models (different input sizes)
│   └── dinov3_vitl16/
│       ├── input1024/vitl16.onnx
│       ├── input224/vitl16.onnx
│       ├── input256/vitl16.onnx
│       └── input512/vitl16.onnx
├── siglip_model/                    # SigLIP2 model ONNX
│   ├── siglip2-base-patch16-224.onnx
│   ├── siglip2-base-patch16-256.onnx
│   ├── siglip2-base-patch16-512.onnx
│   ├── siglip2-large-patch16-256.onnx
│   └── siglip2-large-patch16-512.onnx
├── yolo_model/                      # YOLO config files and models
│   ├── u7.config
│   ├── u7.data
│   └── u7.onnx
├── dll/                             # Runtime dependency libraries (x64/x86)
│   ├── x64/
│   └── x86/
├── Caption/                         # Image captioning result output
├── CellImages/                      # Cropped target images
├── SelectedCellImages/              # Selected target images
├── Concept_Pool/                    # Prototype discovery related data
│   ├── Class_Folder/
│   ├── DINOV3_Feature/
│   ├── Model/
│   └── SIGLIP2_Feature/
├── Prototype/                       # Prototype output
├── YOLODataset/                     # YOLO format dataset
├── ImageTemp/                       # Temporary image cache
├── SAM_Mask/                        # SAM generated masks
├── sam3_result/                     # SAM3 processing results
├── SAM2_Feature/                    # SAM2 extracted features
├── DINOV3_Feature/                  # DINOv3 extracted features
├── SIGLIP2_Feature/                 # SigLIP2 extracted features
├── Handcrafted_Feature/             # Handcrafted features
├── yolo_labeler/                    # YOLO annotation assistant
└── Other runtime DLLs (~50)         # Including CUDA, TensorRT, ONNX Runtime dependencies
```

---

## 📝 Changelog

### v0.1 (2026-09-05)

- 🎉 Initial release
- Integrated SAM2, DINOv3, SigLIP2 vision foundation models
- Supports manual / semi-automatic / fully automatic three annotation modes
- Supports automated prototype discovery and clustering based on HDBSCAN
- Supports YOLO CLI calls and automatic training
- Supports Ollama + LLaVA / Qwen-2.5-VL image captioning

---

## 🤝 Feedback and Support

- **Project Homepage**: [https://qteclab.github.io/MicroAI](https://qteclab.github.io/MicroAI)
- **Issue Feedback**: Please submit via GitHub Issues
- **Contact Email**: 15210590688@163.com

---

## 📄 License

Apache-2.0

---

<p align="center">
<sub>Made with ❤️ by QTecLab</sub>
</p>
