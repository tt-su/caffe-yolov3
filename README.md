# caffe-yolov3

A Caffe implementation of YOLOv3/YOLOv4 for object detection on GPU platforms.

English | [简体中文](README_CN.md)

## Platform
Tested on:
- Ubuntu 16.04 LTS with Jetson TX2
- Ubuntu 16.04 LTS with GTX 1060
- Other GPU platforms (RTX 2080, Jetson TX1, Nano, Xavier, etc.)

**NOTE**: You need to modify `CMakeLists.txt` according to your GPU architecture.

## Prerequisites

### System Requirements
- Ubuntu 16.04 or later
- CUDA 9.0 or later (CUDA 10.0+ recommended for newer GPUs)
- cuDNN
- GPU with compute capability 5.3 or higher

### Dependencies
Install the following dependencies:

```bash
# Install basic dependencies
sudo apt-get update
sudo apt-get install -y libprotobuf-dev libleveldb-dev libsnappy-dev libhdf5-serial-dev protobuf-compiler
sudo apt-get install -y libatlas-base-dev libboost-all-dev libgflags-dev libgoogle-glog-dev liblmdb-dev

# Install OpenCV
sudo apt-get install -y libopencv-dev

# Or install OpenCV from source for better performance
# See: https://docs.opencv.org/master/d7/d9f/tutorial_linux_install.html

# Install CUDA and cuDNN
# Download from NVIDIA website and follow installation instructions
# CUDA: https://developer.nvidia.com/cuda-downloads
# cuDNN: https://developer.nvidia.com/cudnn
```

### Install Caffe
This project requires Caffe to be installed on your system.

```bash
# Clone Caffe repository
cd ~
git clone https://github.com/BVLC/caffe.git
cd caffe

# Copy and modify Makefile.config
cp Makefile.config.example Makefile.config
# Edit Makefile.config to enable CUDA and set correct paths
# Uncomment: USE_CUDNN := 1

# Build Caffe
mkdir build
cd build
cmake ..
make all -j8
make install

# Note the installation path (e.g., /home/yourname/caffe)
# You will need this path for the next step
```

## Installation

### 1. Clone this repository
```bash
git clone https://github.com/ChenYingpeng/caffe-yolov3
cd caffe-yolov3
```

### 2. Configure CMakeLists.txt
Edit `CMakeLists.txt` to match your system configuration:

```bash
# Line 13-25: Update CUDA architecture for your GPU
# Common values:
# - sm_53: Jetson TX1
# - sm_61: GTX 1060, GTX 1070, GTX 1080
# - sm_62: Jetson TX2
# - sm_72: Jetson Xavier
# - sm_75: RTX 2080, RTX 2080Ti

# Line 45-48: Update Caffe include paths
# Replace /home/chen/caffe with your Caffe installation path
include_directories(${PROJECT_INCLUDE_DIR} 
    /path/to/your/caffe/include 
    /path/to/your/caffe/build/include 
)

# Line 55-61: Update library paths
target_link_libraries(yolov3-plugin 
    /path/to/your/caffe/build/lib/libcaffe.so  
    /usr/lib/x86_64-linux-gnu/libglog.so  
    /usr/lib/x86_64-linux-gnu/libgflags.so.2
    /usr/lib/x86_64-linux-gnu/libboost_system.so  
    /usr/lib/x86_64-linux-gnu/libGLEW.so.1.13  
)
```

### 3. Build the project
```bash
mkdir build
cd build
cmake ..
make -j6
```

After successful compilation, executables will be in `build/x86_64/bin/` (or `build/aarch64/bin/` on ARM platforms).

## Dataset Configuration

### COCO Dataset Setup
For evaluation on COCO dataset, you need to download and prepare the dataset:

#### 1. Download COCO Dataset
```bash
# Create a directory for datasets
mkdir -p ~/data/coco2017
cd ~/data/coco2017

# Download validation images (about 1GB)
wget http://images.cocodataset.org/zips/val2017.zip
unzip val2017.zip

# Download annotations (about 241MB)
wget http://images.cocodataset.org/annotations/annotations_trainval2017.zip
unzip annotations_trainval2017.zip
```

#### 2. Directory Structure
After downloading, your COCO dataset should be organized as:
```
~/data/coco2017/
├── val2017/              # Validation images
│   ├── 000000000139.jpg
│   ├── 000000000285.jpg
│   └── ...
└── annotations/
    ├── instances_val2017.json
    └── ...
```

### Custom Dataset
If you want to use your own dataset:
1. Prepare images in a directory (e.g., `my_images/`)
2. For evaluation, organize images with numeric names (e.g., `000001.jpg`, `000002.jpg`)
3. For demo, any image format supported by OpenCV works

## Model Download

### Download Pre-trained Models
Download the pre-trained Caffe models from:
- **Baidu Netdisk**: [Download Link](https://pan.baidu.com/s/1yiCrnmsOm0hbweJBiiUScQ)
- Extract code: (check the link for extraction code if required)

### Model Directory Structure
Create a `caffemodel` directory and place the downloaded models:
```bash
cd /path/to/caffe-yolov3
mkdir caffemodel
# Place downloaded .caffemodel files here
```

Available models:
- `yolov4.caffemodel` - YOLOv4 model
- `yolov3.caffemodel` - YOLOv3 model
- `yolov3-tiny.caffemodel` - YOLOv3-tiny model
- `yolov3-spp.caffemodel` - YOLOv3-SPP model

### Convert from Darknet (Optional)
If you want to convert Darknet models to Caffe format:
- Use the darknet2caffe tool: [https://github.com/ChenYingpeng/darknet2caffe](https://github.com/ChenYingpeng/darknet2caffe)

## Usage

### YOLOv3 Specific Reproduction Guide

If you need to reproduce **YOLOv3** specifically (rather than YOLOv4), note the following:

#### 1. Choose the Right YOLOv3 Configuration
The project provides multiple YOLOv3 input size options:
- `yolov3_416x416.prototxt` - 416x416 input (faster)
- `yolov3_512x512.prototxt` - 512x512 input (balanced)
- `yolov3_608x608.prototxt` - 608x608 input (higher accuracy)

#### 2. Download YOLOv3 Model
Download the `yolov3.caffemodel` file from Baidu Netdisk and place it in the `caffemodel/` directory.

#### 3. YOLOv3 Demo Commands
```bash
cd build

# YOLOv3 416x416 input (recommended for real-time detection)
./x86_64/bin/demo ../prototxt/yolov3_416x416.prototxt ../caffemodel/yolov3.caffemodel ../images/dog.jpg

# YOLOv3 608x608 input (recommended for higher accuracy)
./x86_64/bin/demo ../prototxt/yolov3_608x608.prototxt ../caffemodel/yolov3.caffemodel ../images/person.jpg
```

#### 4. YOLOv3 Evaluation Commands
```bash
cd build

# Evaluate YOLOv3 on COCO dataset
./x86_64/bin/eval ../prototxt/yolov3_608x608.prototxt ../caffemodel/yolov3.caffemodel ~/data/coco2017/val2017/

# Then compute mAP
cd ..
python coco_eval/coco_eval.py \
    --gt-json ~/data/coco2017/annotations/instances_val2017.json \
    --pred-json results/coco_results.json
```

#### 5. YOLOv3 Variants
- **YOLOv3-SPP**: Use `yolov3-spp.prototxt` and `yolov3-spp.caffemodel`
- **YOLOv3-tiny**: Use `yolov3-tiny.prototxt` and `yolov3-tiny.caffemodel` (lightweight version)
- **MobileNet-YOLOv3**: Use `mobilenet_v1_yolov3.prototxt` or `mobilenet_v2_yolov3.prototxt` (mobile-optimized)

#### 6. Key Differences from YOLOv4
- YOLOv3 uses Darknet-53 as the backbone
- YOLOv4 adds improvements like CSPDarknet53, Mish activation, etc.
- If you only need YOLOv3, **you don't need to download YOLOv4 model files**
- All other steps (Caffe installation, dataset configuration, etc.) remain **exactly the same**

### Demo - Single Image Detection
Run object detection on a single image:

```bash
cd build

# Using YOLOv4 model
./x86_64/bin/demo ../prototxt/yolov4.prototxt ../caffemodel/yolov4.caffemodel ../images/dog.jpg

# Using YOLOv3 model (608x608 input)
./x86_64/bin/demo ../prototxt/yolov3_608x608.prototxt ../caffemodel/yolov3.caffemodel ../images/person.jpg

# Using YOLOv3-tiny model
./x86_64/bin/demo ../prototxt/yolov3-tiny.prototxt ../caffemodel/yolov3-tiny.caffemodel ../images/dog.jpg
```

The demo will:
1. Load the model and weights
2. Detect objects in the image
3. Display the image with bounding boxes
4. Print detection results (class, probability, coordinates) in the terminal

### Evaluation - COCO Dataset
Evaluate model performance on COCO validation dataset:

#### Step 1: Generate Detection Results
```bash
cd build

# Run evaluation to generate predictions
./x86_64/bin/eval ../prototxt/yolov4.prototxt ../caffemodel/yolov4.caffemodel /path/to/coco/val2017/

# For example:
./x86_64/bin/eval ../prototxt/yolov4.prototxt ../caffemodel/yolov4.caffemodel ~/data/coco2017/val2017/
```

This will:
- Process all images in the validation set
- Generate `coco_results.json` in the `results/` directory

#### Step 2: Evaluate with COCO API
```bash
# Install pycocotools if not already installed
pip install pycocotools

# Run evaluation script
cd ..  # Go back to project root
python coco_eval/coco_eval.py \
    --gt-json ~/data/coco2017/annotations/instances_val2017.json \
    --pred-json results/coco_results.json
```

#### Step 3: View Results
The evaluation will print metrics including:
- AP (Average Precision) at different IoU thresholds
- AP for different object sizes (small, medium, large)
- AR (Average Recall) metrics
## Evaluation Results

### YOLOv4 (608x608) - This Repository
```
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.428
 Average Precision  (AP) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.664
 Average Precision  (AP) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.461
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.241
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.492
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.575
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=  1 ] = 0.331
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets= 10 ] = 0.517
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.544
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.363
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.609
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.710
```

### YOLOv4 (608x608) - Official Darknet Model
From [AlexeyAB/YoloV4](https://github.com/AlexeyAB/darknet):
```
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.505
 Average Precision  (AP) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.749
 Average Precision  (AP) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.557
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.357
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.559
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.613
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=  1 ] = 0.368
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets= 10 ] = 0.598
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.634
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.500
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.680
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.757
```

## Troubleshooting

### CMake Configuration Issues
If you encounter errors during `cmake ..`:

**Problem**: Cannot find Caffe
```bash
# Solution: Make sure Caffe paths in CMakeLists.txt are correct
# Edit lines 45-48 and 55-61 with your actual Caffe installation path
```

**Problem**: CUDA architecture not supported
```bash
# Solution: Update CMakeLists.txt lines 13-25
# Add or modify -gencode arch=compute_XX,code=sm_XX for your GPU
# Find your GPU's compute capability: https://developer.nvidia.com/cuda-gpus
```

### Runtime Issues
**Problem**: `libcaffe.so: cannot open shared object file`
```bash
# Solution: Add Caffe library path to LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/path/to/caffe/build/lib:$LD_LIBRARY_PATH
# Add this line to ~/.bashrc for permanent effect
```

**Problem**: Out of memory error
```bash
# Solution: Reduce batch size or use smaller input size
# Use yolov3_416x416.prototxt instead of yolov3_608x608.prototxt
```

**Problem**: Segmentation fault when running demo
```bash
# Solution: Check if:
# 1. Model file and weights file paths are correct
# 2. Image file exists and is readable
# 3. GPU has enough memory
# 4. CUDA and cuDNN are properly installed
```

### Build Issues
**Problem**: CUDA compilation errors
```bash
# Solution: Check CUDA version compatibility with your GPU driver
nvidia-smi  # Check driver version
nvcc --version  # Check CUDA version
```

**Problem**: OpenCV not found
```bash
# Solution: Install OpenCV development package
sudo apt-get install libopencv-dev
```

## Quick Start Summary

```bash
# 1. Install dependencies (Caffe, CUDA, OpenCV)
# See Prerequisites section

# 2. Clone and build
git clone https://github.com/ChenYingpeng/caffe-yolov3
cd caffe-yolov3
# Edit CMakeLists.txt with your paths
mkdir build && cd build
cmake .. && make -j6

# 3. Download models
mkdir ../caffemodel
# Download from Baidu link and place in caffemodel/

# 4. Run demo
./x86_64/bin/demo ../prototxt/yolov4.prototxt ../caffemodel/yolov4.caffemodel ../images/dog.jpg

# 5. Run evaluation (optional)
# Download COCO dataset first
./x86_64/bin/eval ../prototxt/yolov4.prototxt ../caffemodel/yolov4.caffemodel ~/data/coco2017/val2017/
cd ..
python coco_eval/coco_eval.py --gt-json ~/data/coco2017/annotations/instances_val2017.json --pred-json results/coco_results.json
```

## Supported Models
- YOLOv4
- YOLOv3 (416x416, 512x512, 608x608)
- YOLOv3-SPP
- YOLOv3-tiny
- MobileNet-v1-YOLOv3
- MobileNet-v2-YOLOv3

## Notes

1. **GPU Only**: This implementation only supports GPU inference. Tested on RTX 2080, GTX 1060, Jetson TX1, TX2, Nano, Xavier, etc.

2. **Caffe Dependency**: You must have Caffe installed and properly configured before building this project.

3. **Model Conversion**: Use [darknet2caffe](https://github.com/ChenYingpeng/darknet2caffe) to convert Darknet models to Caffe format if needed.

4. **Performance**: The Caffe implementation may have slightly different performance compared to the original Darknet implementation due to framework differences.

## References
Appreciate the great work from the following repositories:
- [official/Yolo](https://pjreddie.com/darknet/yolo/)
- [AlexeyAB/YoloV4](https://github.com/AlexeyAB/darknet)
- [darknet2caffe](https://github.com/ChenYingpeng/darknet2caffe)
