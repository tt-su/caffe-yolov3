# caffe-yolov3

基于 Caffe 框架的 YOLOv3/YOLOv4 目标检测实现，支持 GPU 平台。

[English](README.md) | 简体中文

## 平台
已测试平台：
- Ubuntu 16.04 LTS + Jetson TX2
- Ubuntu 16.04 LTS + GTX 1060
- 其他 GPU 平台（RTX 2080、Jetson TX1、Nano、Xavier 等）

**注意**：需要根据您的 GPU 架构修改 `CMakeLists.txt`。

## 环境要求

### 系统要求
- Ubuntu 16.04 或更高版本
- CUDA 9.0 或更高版本（推荐 CUDA 10.0+ 用于新 GPU）
- cuDNN
- 计算能力 5.3 或更高的 GPU

### 依赖安装
安装以下依赖项：

```bash
# 安装基础依赖
sudo apt-get update
sudo apt-get install -y libprotobuf-dev libleveldb-dev libsnappy-dev libhdf5-serial-dev protobuf-compiler
sudo apt-get install -y libatlas-base-dev libboost-all-dev libgflags-dev libgoogle-glog-dev liblmdb-dev

# 安装 OpenCV
sudo apt-get install -y libopencv-dev

# 或从源码安装 OpenCV 以获得更好性能
# 参考: https://docs.opencv.org/master/d7/d9f/tutorial_linux_install.html

# 安装 CUDA 和 cuDNN
# 从 NVIDIA 官网下载并按照说明安装
# CUDA: https://developer.nvidia.com/cuda-downloads
# cuDNN: https://developer.nvidia.com/cudnn
```

### 安装 Caffe
本项目需要预先安装 Caffe 框架。

```bash
# 克隆 Caffe 仓库
cd ~
git clone https://github.com/BVLC/caffe.git
cd caffe

# 复制并修改配置文件
cp Makefile.config.example Makefile.config
# 编辑 Makefile.config 启用 CUDA 并设置正确路径
# 取消注释: USE_CUDNN := 1

# 编译 Caffe
mkdir build
cd build
cmake ..
make all -j8
make install

# 记录安装路径（例如：/home/yourname/caffe）
# 下一步配置时需要用到此路径
```

## 安装步骤

### 1. 克隆本仓库
```bash
git clone https://github.com/ChenYingpeng/caffe-yolov3
cd caffe-yolov3
```

### 2. 配置 CMakeLists.txt
编辑 `CMakeLists.txt` 以匹配您的系统配置：

```bash
# 第 13-25 行：更新您的 GPU CUDA 架构
# 常见配置值：
# - sm_53: Jetson TX1
# - sm_61: GTX 1060, GTX 1070, GTX 1080
# - sm_62: Jetson TX2
# - sm_72: Jetson Xavier
# - sm_75: RTX 2080, RTX 2080Ti

# 第 45-48 行：更新 Caffe 头文件路径
# 将 /home/chen/caffe 替换为您的 Caffe 安装路径
include_directories(${PROJECT_INCLUDE_DIR} 
    /path/to/your/caffe/include 
    /path/to/your/caffe/build/include 
)

# 第 55-61 行：更新库文件路径
target_link_libraries(yolov3-plugin 
    /path/to/your/caffe/build/lib/libcaffe.so  
    /usr/lib/x86_64-linux-gnu/libglog.so  
    /usr/lib/x86_64-linux-gnu/libgflags.so.2
    /usr/lib/x86_64-linux-gnu/libboost_system.so  
    /usr/lib/x86_64-linux-gnu/libGLEW.so.1.13  
)
```

### 3. 编译项目
```bash
mkdir build
cd build
cmake ..
make -j6
```

编译成功后，可执行文件位于 `build/x86_64/bin/`（ARM 平台为 `build/aarch64/bin/`）。

## 数据集配置

### COCO 数据集配置
如需在 COCO 数据集上评估模型，需要下载并准备数据集：

#### 1. 下载 COCO 数据集
```bash
# 创建数据集目录
mkdir -p ~/data/coco2017
cd ~/data/coco2017

# 下载验证集图像（约 1GB）
wget http://images.cocodataset.org/zips/val2017.zip
unzip val2017.zip

# 下载标注文件（约 241MB）
wget http://images.cocodataset.org/annotations/annotations_trainval2017.zip
unzip annotations_trainval2017.zip
```

#### 2. 目录结构
下载完成后，COCO 数据集应按如下方式组织：
```
~/data/coco2017/
├── val2017/              # 验证集图像
│   ├── 000000000139.jpg
│   ├── 000000000285.jpg
│   └── ...
└── annotations/
    ├── instances_val2017.json
    └── ...
```

### 自定义数据集
如果要使用自己的数据集：
1. 将图像放在一个目录中（如 `my_images/`）
2. 用于评估时，按数字命名图像（如 `000001.jpg`、`000002.jpg`）
3. 用于演示时，支持 OpenCV 可读取的任何图像格式

## 模型下载

### 下载预训练模型
从以下链接下载预训练的 Caffe 模型：
- **百度网盘**: [下载链接](https://pan.baidu.com/s/1yiCrnmsOm0hbweJBiiUScQ)
- 提取码：（如需要，请查看链接获取提取码）

### 模型目录结构
创建 `caffemodel` 目录并放置下载的模型：
```bash
cd /path/to/caffe-yolov3
mkdir caffemodel
# 将下载的 .caffemodel 文件放在这里
```

可用模型：
- `yolov4.caffemodel` - YOLOv4 模型
- `yolov3.caffemodel` - YOLOv3 模型
- `yolov3-tiny.caffemodel` - YOLOv3-tiny 模型
- `yolov3-spp.caffemodel` - YOLOv3-SPP 模型

### 从 Darknet 转换（可选）
如需将 Darknet 模型转换为 Caffe 格式：
- 使用 darknet2caffe 工具：[https://github.com/ChenYingpeng/darknet2caffe](https://github.com/ChenYingpeng/darknet2caffe)

## 使用方法

### YOLOv3 专门复现指南

如果您需要复现 **YOLOv3** 版本（而不是 YOLOv4），请注意以下要点：

#### 1. 选择合适的 YOLOv3 配置文件
本项目提供多个 YOLOv3 的输入尺寸选项：
- `yolov3_416x416.prototxt` - 416x416 输入（速度更快）
- `yolov3_512x512.prototxt` - 512x512 输入（平衡）
- `yolov3_608x608.prototxt` - 608x608 输入（精度更高）

#### 2. 下载 YOLOv3 模型
从百度网盘下载 `yolov3.caffemodel` 文件，放置在 `caffemodel/` 目录中。

#### 3. YOLOv3 演示命令
```bash
cd build

# YOLOv3 416x416 输入（推荐用于实时检测）
./x86_64/bin/demo ../prototxt/yolov3_416x416.prototxt ../caffemodel/yolov3.caffemodel ../images/dog.jpg

# YOLOv3 608x608 输入（推荐用于精度要求高的场景）
./x86_64/bin/demo ../prototxt/yolov3_608x608.prototxt ../caffemodel/yolov3.caffemodel ../images/person.jpg
```

#### 4. YOLOv3 评估命令
```bash
cd build

# 在 COCO 数据集上评估 YOLOv3
./x86_64/bin/eval ../prototxt/yolov3_608x608.prototxt ../caffemodel/yolov3.caffemodel ~/data/coco2017/val2017/

# 然后计算 mAP
cd ..
python coco_eval/coco_eval.py \
    --gt-json ~/data/coco2017/annotations/instances_val2017.json \
    --pred-json results/coco_results.json
```

#### 5. YOLOv3 变体
- **YOLOv3-SPP**: 使用 `yolov3-spp.prototxt` 和 `yolov3-spp.caffemodel`
- **YOLOv3-tiny**: 使用 `yolov3-tiny.prototxt` 和 `yolov3-tiny.caffemodel`（轻量级版本）
- **MobileNet-YOLOv3**: 使用 `mobilenet_v1_yolov3.prototxt` 或 `mobilenet_v2_yolov3.prototxt`（移动端优化）

#### 6. 与 YOLOv4 的主要区别
- YOLOv3 使用 Darknet-53 作为骨干网络
- YOLOv4 增加了 CSPDarknet53、Mish 激活函数等改进
- 如果只需要复现 YOLOv3，**不需要下载 YOLOv4 的模型文件**
- 所有其他步骤（Caffe 安装、数据集配置等）**完全相同**

### 演示 - 单张图像检测
对单张图像运行目标检测：

```bash
cd build

# 使用 YOLOv4 模型
./x86_64/bin/demo ../prototxt/yolov4.prototxt ../caffemodel/yolov4.caffemodel ../images/dog.jpg

# 使用 YOLOv3 模型（608x608 输入）
./x86_64/bin/demo ../prototxt/yolov3_608x608.prototxt ../caffemodel/yolov3.caffemodel ../images/person.jpg

# 使用 YOLOv3-tiny 模型
./x86_64/bin/demo ../prototxt/yolov3-tiny.prototxt ../caffemodel/yolov3-tiny.caffemodel ../images/dog.jpg
```

演示程序将：
1. 加载模型和权重
2. 检测图像中的目标
3. 显示带有边界框的图像
4. 在终端打印检测结果（类别、概率、坐标）

### 评估 - COCO 数据集
在 COCO 验证集上评估模型性能：

#### 步骤 1：生成检测结果
```bash
cd build

# 运行评估生成预测结果
./x86_64/bin/eval ../prototxt/yolov4.prototxt ../caffemodel/yolov4.caffemodel /path/to/coco/val2017/

# 例如：
./x86_64/bin/eval ../prototxt/yolov4.prototxt ../caffemodel/yolov4.caffemodel ~/data/coco2017/val2017/
```

这将：
- 处理验证集中的所有图像
- 在 `results/` 目录生成 `coco_results.json`

#### 步骤 2：使用 COCO API 评估
```bash
# 如尚未安装 pycocotools，先安装
pip install pycocotools

# 运行评估脚本
cd ..  # 返回项目根目录
python coco_eval/coco_eval.py \
    --gt-json ~/data/coco2017/annotations/instances_val2017.json \
    --pred-json results/coco_results.json
```

#### 步骤 3：查看结果
评估将打印以下指标：
- AP（平均精度）在不同 IoU 阈值
- 不同目标大小的 AP（小、中、大）
- AR（平均召回率）指标

## 评估结果

### YOLOv4 (608x608) - 本仓库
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

### YOLOv4 (608x608) - 官方 Darknet 模型
来自 [AlexeyAB/YoloV4](https://github.com/AlexeyAB/darknet)：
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

## 问题排查

### CMake 配置问题
运行 `cmake ..` 时遇到错误：

**问题**：找不到 Caffe
```bash
# 解决方案：确保 CMakeLists.txt 中的 Caffe 路径正确
# 编辑第 45-48 行和第 55-61 行，填入实际的 Caffe 安装路径
```

**问题**：不支持 CUDA 架构
```bash
# 解决方案：更新 CMakeLists.txt 第 13-25 行
# 为您的 GPU 添加或修改 -gencode arch=compute_XX,code=sm_XX
# 查找 GPU 的计算能力：https://developer.nvidia.com/cuda-gpus
```

### 运行时问题
**问题**：`libcaffe.so: cannot open shared object file`
```bash
# 解决方案：将 Caffe 库路径添加到 LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/path/to/caffe/build/lib:$LD_LIBRARY_PATH
# 将此行添加到 ~/.bashrc 以永久生效
```

**问题**：内存不足错误
```bash
# 解决方案：减小批大小或使用更小的输入尺寸
# 使用 yolov3_416x416.prototxt 而不是 yolov3_608x608.prototxt
```

**问题**：运行演示时出现段错误
```bash
# 解决方案：检查是否：
# 1. 模型文件和权重文件路径正确
# 2. 图像文件存在且可读
# 3. GPU 有足够内存
# 4. CUDA 和 cuDNN 已正确安装
```

### 编译问题
**问题**：CUDA 编译错误
```bash
# 解决方案：检查 CUDA 版本与 GPU 驱动的兼容性
nvidia-smi  # 检查驱动版本
nvcc --version  # 检查 CUDA 版本
```

**问题**：找不到 OpenCV
```bash
# 解决方案：安装 OpenCV 开发包
sudo apt-get install libopencv-dev
```

## 快速开始总结

### YOLOv3 快速开始
```bash
# 1. 安装依赖（Caffe、CUDA、OpenCV）
# 见"环境要求"部分

# 2. 克隆并编译
git clone https://github.com/ChenYingpeng/caffe-yolov3
cd caffe-yolov3
# 编辑 CMakeLists.txt 填入您的路径
mkdir build && cd build
cmake .. && make -j6

# 3. 下载 YOLOv3 模型
mkdir ../caffemodel
# 从百度网盘下载 yolov3.caffemodel 并放置在 caffemodel/ 目录

# 4. 运行 YOLOv3 演示
./x86_64/bin/demo ../prototxt/yolov3_608x608.prototxt ../caffemodel/yolov3.caffemodel ../images/dog.jpg

# 5. 运行 YOLOv3 评估（可选）
# 首先下载 COCO 数据集
./x86_64/bin/eval ../prototxt/yolov3_608x608.prototxt ../caffemodel/yolov3.caffemodel ~/data/coco2017/val2017/
cd ..
python coco_eval/coco_eval.py --gt-json ~/data/coco2017/annotations/instances_val2017.json --pred-json results/coco_results.json
```

### YOLOv4 快速开始
```bash
# 步骤 1-3 同上

# 4. 运行 YOLOv4 演示
./x86_64/bin/demo ../prototxt/yolov4.prototxt ../caffemodel/yolov4.caffemodel ../images/dog.jpg

# 5. 运行 YOLOv4 评估（可选）
./x86_64/bin/eval ../prototxt/yolov4.prototxt ../caffemodel/yolov4.caffemodel ~/data/coco2017/val2017/
cd ..
python coco_eval/coco_eval.py --gt-json ~/data/coco2017/annotations/instances_val2017.json --pred-json results/coco_results.json
```

## 支持的模型
- YOLOv4
- YOLOv3 (416x416, 512x512, 608x608)
- YOLOv3-SPP
- YOLOv3-tiny
- MobileNet-v1-YOLOv3
- MobileNet-v2-YOLOv3

## 注意事项

1. **仅支持 GPU**：本实现仅支持 GPU 推理。已在 RTX 2080、GTX 1060、Jetson TX1、TX2、Nano、Xavier 等平台测试。

2. **Caffe 依赖**：编译本项目前必须先安装并正确配置 Caffe。

3. **模型转换**：如需转换 Darknet 模型为 Caffe 格式，使用 [darknet2caffe](https://github.com/ChenYingpeng/darknet2caffe) 工具。

4. **性能差异**：由于框架差异，Caffe 实现的性能可能与原始 Darknet 实现略有不同。

## 参考资料
感谢以下仓库的出色工作：
- [official/Yolo](https://pjreddie.com/darknet/yolo/)
- [AlexeyAB/YoloV4](https://github.com/AlexeyAB/darknet)
- [darknet2caffe](https://github.com/ChenYingpeng/darknet2caffe)
