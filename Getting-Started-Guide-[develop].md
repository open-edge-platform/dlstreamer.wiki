# Table of contents
1.&nbsp;&nbsp;[Introduction](#introduction)  
2.&nbsp;&nbsp;[Acquire data and sources](#acquire-data-and-sources)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1.&nbsp;&nbsp;[Clone Gstreamer Video Analytics repository](#clone-gstreamer-video-analytics-repository)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2.&nbsp;&nbsp;[Download models in IR format](#download-models)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.3.&nbsp;&nbsp;[Prepare video files](#prepare-video-files)  
3.&nbsp;&nbsp;[Install Gstreamer Video Analytics plugin](#install-gstreamer-video-analytics-plugin)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.&nbsp;&nbsp;[Install in docker image](#install-in-docker-image)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1&nbsp;&nbsp;[Build docker image from sources](#build-docker-image-from-sources)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.2&nbsp;&nbsp;[Download pre-built docker image](#download-pre-built-docker-image)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3&nbsp;&nbsp;[Run docker image](#run-docker-image)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.&nbsp;&nbsp;[Install on host machine](#install-on-host-machine)  
4.&nbsp;&nbsp;[Run samples](#run-samples)  
5.&nbsp;&nbsp;[Advanced usage](#advanced-usage)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1.&nbsp;&nbsp;[Use Caffe models](#use-caffe-models)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.2.&nbsp;&nbsp;[Use TensorFlow models](#use-tensorflow-models)  

# 1. Introduction <a name="introduction"></a>

This Getting Started Guide provides detailed instructions on how to start working with GStreamer Video Analytics plugin (GVA plugin).
The GVA plugin contains multiple GStreamer elements to construct various pipelines. Some elements can run inference operations (detection, classification, identification), other can output inference results to screen (for instance, as overlay on top of the video) and dump results to file or publish results to popular message brokers Kafka and MQTT.  
Consider a simple GStreamer pipeline:
```sh
gst-launch-1.0 filesrc location=cut.mp4 ! decodebin ! videoconvert ! gvadetect model=face-detection-adas-0001.xml ! gvaclassify model=emotions-recognition-retail-0003.xml model-proc=emotions-recognition-retail-0003.json ! gvawatermark ! ximagesink sync=false
```
This pipeline shows the usage of standard GStreamer plugins `filesrc`, `decodebin` and `videoconvert` which load, decode and convert video file `cut.mp4` to format suitable for GVA elements. 
*  GVA element `gvadetect` uses given `model` to perform detection on each frame of the video file `cut.mp4`. It generates regions of interest (ROIs) - list of regions where detection happened. These ROIs are used by the the next GVA element in the pipeline provided above - `gvaclassify`. 
* GVA element `gvaclassify` uses given `model` and `model-proc` to classify on each ROIs on video frame. `model-proc` is a json file which configures output layer name and labels list. `gvaclassify` references to this file to interpret the results correctly. 
*  GVA element `gvawatermark` visualizes detection and classification results on top of playing video. Results can be observed on the picture below.
<div align="center"><img src="https://user-images.githubusercontent.com/26006277/58331727-6d683d00-7e42-11e9-8659-76a1f4d1c8fa.png" width=900/></div>

This article is divided into the following sections:

Paragraph 2 <b>[Acquire data and sources](#acquire-data-and-sources)</b> describes what data to prepare on host machine for running available samples and GStreamer pipelines with GVA elements like above. You will download CNN (Convolutional Neural Network) models in IR (Intermediate Representation) format used by OpenVINO<sup>&#8482;</sup> and GVA elements. IR model is represented as pair of files: .xml for describing topology and .bin containing weights. Also you will prepare your video files for inference.

Paragraph 3 <b>[Install Gstreamer Video Analytics plugin](#install-gstreamer-video-analytics-plugin)</b> describes two options to install GVA plugin: on a docker image or on host machine. If you choose docker image, you can either build it yourself or download pre-built version. If you choose host machine, you will need to build GVA from source.

Paragraph 4 <b>[Run samples](#run-samples)</b> describes how to run samples. The data preparation for this section is described in section 2. For docker image, the folders including video files and model files are mounted from host and environment variables are set; for host machine, only environment variables are set.

Paragraph 5 <b>[Advanced usage](#advanced-usage)</b> describes more GVA plugin samples in advanced usages. It will show scenarios how to convert the original CNN models in Caffe and TensorFlow into IR format by OpenVINO<sup>&#8482;</sup>'s [Model Optimizer](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_prepare_model_convert_model_Converting_Model.html). The converted models will be used by GVA inference elements.

# 2. Acquire data and sources <a name="acquire-data-and-sources"></a>

First, create directories to store the data which will be used by the video analytics samples in section 4:
```sh
mkdir ~/gva
mkdir ~/gva/data
mkdir ~/gva/data/models
mkdir ~/gva/data/models/intel
mkdir ~/gva/data/models/common
mkdir ~/gva/data/video
```

## 2.1. Clone Gstreamer Video Analytics repository <a name="clone-gstreamer-video-analytics-repository"></a>
```sh
# Download GVA repository
git clone https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins.git ~/gva/gstreamer-plugins
cd ~/gva/gstreamer-plugins
git submodule init
git submodule update
```
## 2.2. Download models in IR format <a name="download-models"></a>
Models in IR format can be downloaded by Model Downloader tool of [Open Model Zoo](https://github.com/opencv/open_model_zoo) (OMZ). IR model is the format which can be used directly by samples, please use following commands to download a set of IR models used by section 4.
```sh
# Download OMZ to have Model Downloader
git clone https://github.com/opencv/open_model_zoo.git ~/gva/open_model_zoo

# Download models listed in intel_models_for_samples.LST into ~/gva/data/models/intel folder
cd ~/gva/open_model_zoo/model_downloader
python3 downloader.py --list ~/gva/gstreamer-plugins/samples/model_downloader_configs/intel_models_for_samples.LST -o ~/gva/data/models/intel
```
The above commands will download several models in IR format which are ready to be used with GVA elements and which are required for samples to run. 

## 2.3. Prepare video files <a name="prepare-video-files"></a>
GVA plugin doesn't include any video files because of license limit, you can download video files from stock video site, for example, [Pexels](https://www.pexels.com/videos). Any video with cars, pedestrians, humans, human faces can be used. Make sure videos are in mp4 container with H.264 encoded video. Refer to following commands to copy downloaded video files to `~/gva/data/video` directory:
```sh
# uncomment below and use with appropriate videos path
# cp <path/to/downloaded/videos/folder>/* ~/gva/data/video
```

# 3. Install Gstreamer Video Analytics plugin <a name="install-gstreamer-video-analytics-plugin"></a>

There are two options to install GVA plugin:
* On docker image: Installation will be run in a docker image in host. This way is simple and host environment will not be touched; GVA plugin will be used inside docker image. Go to <b>[Install in docker image](#install-in-docker-container)</b> for this option.
* Directly on host: All dependent components and GVA plugin will be installed and built directly on host. This will change host system and manual installation process consumes more time. Go to <b>[Install on host machine](#install-on-host-machine)</b> for this option.

## 3.1. Install in docker image <a name="install-in-docker-image"></a>

### 3.1.1 Install [Docker CE](https://docs.docker.com/install/)

### 3.1.2 Acquire docker image
There are two options to install:
* Build from source: Run `docker build` command using Dockerfile. It might some time to complete whole build process. Go to <b>[Build docker image from sources](#build-docker-image-from-sources)</b> for this option.
* Download pre-built image from docker registry: Run `docker pull` command to download pre-built docker image. Go to <b>[Download pre-built docker image](#download-pre-built-docker-image)</b> for this option. This option has binary GVA plugin ready to use, so takes the least time.

### 3.1.3. Build docker image from sources <a name="build-docker-image-from-sources"></a>
Run following commands to start build process:
```sh
cd ~/gva/gstreamer-plugins/docker  # was cloned on step 2.1 of current instruction
./build_docker_image.sh
```
The build process runs automatically and takes quite a while to complete, it will build docker image named `gstreamer-plugins:latest`.  
When build is completed, jump to <b>[Run docker image](#run-docker-image)</b>

### 3.1.4. Download pre-built docker image <a name="download-pre-built-docker-image"></a>
To download pre-built image, please have docker registry available: https://nnlsdpdocker-repo.inn.intel.com. Let's check it:
```sh
docker login nnlsdpdocker-repo.inn.intel.com  # use your IDSID to login
docker pull nnlsdpdocker-repo.inn.intel.com/va/gstreamer-plugins:latest
docker tag nnlsdpdocker-repo.inn.intel.com/va/gstreamer-plugins:latest gstreamer-plugins:latest
```
If this error happens:
```sh
Error response from daemon: Get https://nnlsdpdocker-repo.inn.intel.com/v2/: x509: certificate signed by unknown authority
```
Then follow [this steps](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/wikis/Secure-docker-registry) to fix the certification issue and try again. If it doesn't help, please try other installing alternatives: <b>[Build docker image from sources](#build-docker-image-from-sources)</b>.  
If downloaded pre-built image successfully, go to <b>[Run docker image](#run-docker-image)</b>

### 3.1.5. Run docker image <a name="run-docker-image"></a>
####  Before start, we should validate the docker image. <a name="validate-docker-image"></a> 

Validate docker image named `gstreamer-plugins:latest` with following command:
```sh
docker images | grep gstreamer-plugins | grep latest
```
Command above should return you a line with image `gstreamer-plugins:latest` description. If image is absent in your output, please take a step back to [Install in docker image](#install-in-docker-image).  
After validation, the docker image is ready to run. This requires the data prepared in section 2. First, the file directory must be mounted from host. Secondly, samples must know the mount point, so a few environment variables must be set. Please choose one of the options below:
* <b>[Run docker image with command](#run-docker-container-with-command)</b>
* <b>[Run docker image with script](#run-docker-container-with-script)</b>

#### Run docker image with command <a name="run-docker-image-with-command"></a>
Some GVA plugin samples use display, so following command should be used to connect the host's system X server from docker image:
```sh
xhost local:root
```
Template of command to run container is:
```sh
docker run -it --privileged --net=host \
\
-v ~/.Xauthority:/root/.Xauthority \
-v /tmp/.X11-unix:/tmp/.X11-unix \
-e DISPLAY=$DISPLAY \
-e HTTP_PROXY=$HTTP_PROXY \
-e HTTPS_PROXY=$HTTPS_PROXY \
-e http_proxy=$http_proxy \
-e https_proxy=$https_proxy \
\
-v <intel_models_path>:/root/intel_models:ro \
-v <common_models_path>:/root/common_models:ro \
-e MODELS_PATH=/root/intel_models:/root/common_models \
\
-v <video_datasets_path>:/root/video-examples:ro \
-e VIDEO_EXAMPLES_DIR=/root/video-examples \
\
gstreamer-plugins:latest
```
If you followed previous instructions, here is a multi-liner that you can copy and paste:
```sh
docker run -it --privileged --net=host \
\
-v ~/.Xauthority:/root/.Xauthority \
-v /tmp/.X11-unix:/tmp/.X11-unix \
-e DISPLAY=$DISPLAY \
-e HTTP_PROXY=$HTTP_PROXY \
-e HTTPS_PROXY=$HTTPS_PROXY \
-e http_proxy=$http_proxy \
-e https_proxy=$https_proxy \
\
-v ~/gva/data/models/intel:/root/intel_models:ro \
-v ~/gva/data/models/common:/root/common_models:ro \
-e MODELS_PATH=/root/intel_models:/root/common_models \
\
-v ~/gva/data/video:/root/video-examples:ro \
-e VIDEO_EXAMPLES_DIR=/root/video-examples \
\
gstreamer-plugins:latest
```
Here are the meaning of some options in the command:
* Option `--privileged` is required for docker container to access host system's GPU
* Option `--net=host` provides host network access to container. It is needed for correct interaction with X server
* Files `~/.Xauthority` and `/tmp/.X11-unix` mapped to the container are needed to ensure smooth authentication with X server
* `-v` instances are needed to map host system directories inside docker container
* `-e` instances set docker container environment variables. Samples need them some of them set correctly to operate. Proxy variables are needed if host is behind firewall.

The docker image has GVA plugin installed, after command `docker run`, you should be inside the docker image with GVA plugin installed; go to <b>[Run samples](#run-samples)</b> to run samples.

#### Run docker image with script <a name="run-docker-image-with-script"></a>
Different from previous section, this section uses script `run_docker_container.sh` to run it, let's try to run help message and print the script usage first:
```sh
cd ~/gva/gstreamer-plugins/docker  # was cloned on step 2.1 of current instruction
./run_docker_container.sh -h  # call help
```
This is the help message:
```sh
usage: sudo ./run_docker_container.sh [--video-examples-path=<path>]
[--intel-models-path=<path>] [--models-path=<path>] [--image-name=<name>]
```
Here are the list of commands to run script:
```sh
cd ~/gva/gstreamer-plugins/docker  # essential
export DATA_PATH=~/gva/data  # essential
sudo ./run_docker_container.sh --video-examples-path=$DATA_PATH/video --intel-models-path=$DATA_PATH/models/intel --models-path=$DATA_PATH/models/common --image-name=gstreamer-plugins:latest
```
After the last command, you should be inside the docker image with GVA plugin installed. Go to <b>[Run samples](#run-samples)</b> to do the rest steps.

## 3.2. Install on host machine <a name="install-on-host-machine"></a>
The instruction of this section is validated on Ubuntu 18.04

### Build dependencies
Please install following system packages required by the following steps:
```sh
sudo apt update && sudo apt install -y --no-install-recommends \
       wget \
       cpio \
       cmake \
       sudo \
       lsb-release \
       gcc \
       g++ \
       make \
       mesa-utils \
       gdb \
       vim \
       mc \
       ocl-icd-libopencl1 \
       clinfo \
       vainfo
```

#### Download and install OpenVINO<sup>&#8482;</sup> 2019 R1.1
Please register and download [2019 R1.1](https://software.seek.intel.com/openvino-toolkit) OpenVINO<sup>&#8482;</sup> toolkit for Linux. Make sure you're downloading 2019 R1.1 version. after extracting the package to a local directory, run installation script:
```sh
sudo ./install_GUI.sh
```
At installation wizard, follow steps by keeping the default settings until the customizing components step, <b>Exclude</b> OpenVX and MediaSDK from selection list. Click "Next" and finish the rest steps by keeping the default settings and finally start installation process.

#### Install OpenVINO<sup>&#8482;</sup> dependencies
After successfully completing installation you should get root folder /opt/intel/openvino (if you hadn't changed it during OpenVINO<sup>&#8482;</sup> installation). Navigate to this folder and run:
```sh
cd /opt/intel/openvino/install_dependencies/
sudo -E ./install_openvino_dependencies.sh
```

#### Install OpenCL
Check if OpenCL drivers are installed:
```sh
clinfo
```
If output message includes "Number of platforms: 0", the driver is not installed yet, so run following script to install it:
```sh
cd /opt/intel/openvino/install_dependencies/
sudo -E ./install_NEO_OCL_driver.sh
```
If it ends with an error while installing debian packages (you'll see it in terminal output), manually remove them (sudo dpkg -P <package_name>), and then fix install_NEO_OCL_driver.sh, so that it will install not all packages (*.deb), but only one deb package - something like intel-opencl_18.28.11080_amd64.deb. Try to run it once more and check if it has ended successfully.  

#### Setup OpenVINO<sup>&#8482;</sup> environment variables into current shell:
```sh
source /opt/intel/openvino/bin/setupvars.sh
```

#### Install Media Driver, GStreamer, GStramer VA-API from PPA
To install these dependencies you should use script `install_dependencies.sh`:
```sh
cd ~/gva/gstreamer-plugins/scripts  # was cloned on step 2.1 of current instruction
./install_dependencies.sh
```

#### Check components installation
Before proceeding further, please reboot your machine. <b>That's essential</b>  
After reboot please check components installation as shown below. If you are not able to get expected output, please make sure you followed instructions above correctly and retry installation process. If it doesn't help, please create an issue on GitHub [here](https://github.com/opencv/gst-video-analytics/issues)

* Check OpenCL:  
   ```sh
   clinfo
   ```
   It must have a solid output starting with "Number of Platforms" more than 0 line.
* Check VA-API:  
   Run vainfo and check that iHD driver is found and initialized successfully
   ```sh
   cd ~/gva/gstreamer-plugins/scripts  # was cloned on step 2.1 of current instruction
   source ./setup_env.sh
   vainfo
   ```
   Output shouldn't contain any error messages, iHD driver must be found

### Install message brokers [OPTIONAL]
Installation of message brokers will enable capability of `gvametapublish` element to publish inference results to Kafka or MQTT. Note that `gvametapublish` element will be able to publish inference results to file even if you skip this step.  
```sh
cd ~/gva/gstreamer-plugins/scripts/  # was cloned on step 2.1 of current instruction
./install_metapublish_dependencies.sh
```
### Build GVA plugin
At this point, when all dependencies are installed, you can finally build GVA plugin
```sh
source /opt/intel/openvino/bin/setupvars.sh

# build GVA plugin
mkdir ~/gva/gstreamer-plugins/build  # was cloned on step 2.1 of current instruction
cd ~/gva/gstreamer-plugins/build
cmake ..
make -j8

# export environment variables
export MODELS_PATH=~/gva/data/models/intel:~/gva/data/models/common  # to run samples
export VIDEO_EXAMPLES_DIR=~/gva/data/video  # to run samples
export GST_PLUGIN_PATH=$GST_PLUGIN_PATH:~/gva/gstreamer-plugins/build/intel64/Release/lib  # for GVA elements to be available system-wide
```
<b>Important:</b> you will have to `export` variables above in each terminal session to use GVA plugin and run samples. Consider alternatives, like putting these `export`s to `~/.bashrc` file, which automatically executes in background with new terminal session.

If you're struggling with some problems at this step, please create an issue on GitHub [here](https://github.com/opencv/gst-video-analytics/issues). Meanwhile consider other simpler way of installing GVA plugin - <b>[Install in docker image](#install-in-docker-image)</b>.

If you successfully built GVA plugin, the time has come to <b>[Run samples](#run-samples)</b>

# 4. Run samples <a name="run-samples"></a>
## GVA plugin installation check
Before you run samples, let's check how good you followed instructions above:
* Environment variables:
   ```sh
   env | grep MODELS_PATH  # should output one ore more directories. Check that these directories contain models as expected
   env | grep VIDEO_EXAMPLES_DIR  # should output directory. Check that this directory contains videos as expected
   ```
* GVA plugin installation:
   ```sh
   gst-inspect-1.0 | grep gva  # should output GVA elements like gvadetect, gvaclassify, etc.
   ```
   If it does not output GVA elements, you won't be able to run samples and use GVA plugin. Please check `GST_PLUGIN_PATH` variable and content of folder set in `GST_PLUGIN_PATH` if it's specified. `GST_PLUGIN_PATH` should point to folder with GVA plugin `.so` files. Also you can check carefully again with instructions provided above.

## Run samples
Let's jump to repo folder:
```sh
cd ~/gva/gstreamer-plugins  # was cloned on step 2.1 of current instruction
```
Full list of shell samples with descriptions can be found [here](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/blob/master/samples/shell/README.md). This instruction is quite extensive, so if you just want a  quick and easy dive-in, you do following:
```sh
./samples/shell/face_detection_and_classification.sh
```
Besides shell samples, there are C++ samples. For example:
```sh
./samples/cpp/face_attributes/build_and_run.sh
```
<b>Note:</b> Before running samples make sure you have sourced OpenVINO<sup>&#8482;</sup> environment variables (if you're in docker container, it will be already sourced when the container starts):
```sh
source /opt/intel/computer_vision_sdk/bin/setupvars.sh
```
During sample run you should see a video with object detection and attributes recognition (boxes around faces are drawn on video frames along with recognized attributes).

Learn from samples sources how GVA elements should be used.

<b>Important:</b> you won't be able to run following samples at this point:
* `samples/shell/object_detection_ssd.sh` (ssd300 model is absent)
* `samples/shell/object_detection_and_transcode.sh` (mobilenet-ssd model is absent)
* `samples/cpp/object_detection_demo_yolov3_async` (yolov3 model is absent)

To run these patricular samples and learn how to convert models of different format to IR representation and use them in GVA elements continue with [Advanced usage](#advanced-usage)

# 5. Advanced usage <a name="advanced-usage"></a>
Let's look at the process of converting arbitrary models to IR representation on real examples. First, you will need [Model Optimizer](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_Deep_Learning_Model_Optimizer_DevGuide.html):
```sh
git clone https://github.com/opencv/dldt.git ~/gva/dldt  # contains folder model-optimizer
```
Then, setup environment using [Installation instructions](https://github.com/opencv/dldt/blob/2018/model-optimizer/README.md)  
Then, install the following version of tensorflow:
```sh
pip install tensorflow==1.12.0 --upgrade
```
## 5.1. Use Caffe models <a name="use-caffe-models"></a>
### Example 1. Run object detection with ssd300 model
```sh
mkdir -p ~/gva/data/models/non_ir/ssd300  # to hold downloads
cd ~/gva/open_model_zoo/model_downloader  # was cloned on step 2.2 of current instruction
python3 downloader.py --name ssd300 -o ~/gva/data/models/non_ir/ssd300  # download ssd300

# convert model
cd ~/gva/dldt/model-optimizer  # was cloned on step 5.1 of current instruction
python3 mo.py --framework caffe --input_model ~/gva/data/models/non_ir/ssd300/object_detection/common/ssd/300/caffe/models/VGGNet/VOC0712Plus/SSD_300x300_ft/VGG_VOC0712Plus_SSD_300x300_ft_iter_160000.caffemodel --input_proto ~/gva/data/models/non_ir/ssd300/object_detection/common/ssd/300/caffe/models/VGGNet/VOC0712Plus/SSD_300x300_ft/deploy.prototxt --data_type FP32 --mean_values data[104.0,117.0,123.0] --output_dir ~/gva/data/models/common/ssd300-fp32/

# give handy names
mv ~/gva/data/models/common/ssd300-fp32/VGG_VOC0712Plus_SSD_300x300_ft_iter_160000.xml ~/gva/data/models/common/ssd300-fp32/ssd300.xml
mv ~/gva/data/models/common/ssd300-fp32/VGG_VOC0712Plus_SSD_300x300_ft_iter_160000.bin ~/gva/data/models/common/ssd300-fp32/ssd300.bin

rm -rf ~/gva/data/models/non_ir/ssd300  # delete ssd300 in Caffe format

# run object detection sample
cd ~/gva/gstreamer-plugins  # was cloned on step 2.1 of current instruction
source /opt/intel/computer_vision_sdk/bin/setupvars.sh
./samples/shell/object_detection_ssd.sh
```

### Example 2. Run object detection with mobilenet-ssd model
```sh
mkdir -p ~/gva/data/models/non_ir/mobilenet-ssd  # to hold downloads
cd ~/gva/open_model_zoo/model_downloader  # was cloned on step 2.2 of current instruction
python3 downloader.py --name mobilenet-ssd -o ~/gva/data/models/non_ir/mobilenet-ssd  # download mobilenet-ssd

# convert model
cd ~/gva/dldt/model-optimizer  # was cloned on step 5.1 of current instruction
python3 mo.py --framework caffe --input_model ~/gva/data/models/non_ir/mobilenet-ssd/object_detection/common/mobilenet-ssd/caffe/mobilenet-ssd.caffemodel --input_proto ~/gva/data/models/non_ir/mobilenet-ssd/object_detection/common/mobilenet-ssd/caffe/mobilenet-ssd.prototxt --data_type FP32 --mean_values data[127.5,127.5,127.5] --scale_values data[127.50223128904757] --output_dir ~/gva/data/models/common/mobilenet-ssd-fp32/

rm -rf ~/gva/data/models/non_ir/mobilenet-ssd  # delete mobilenet-ssd in Caffe format

# run object detection sample
cd ~/gva/gstreamer-plugins  # was cloned on step 2.1 of current instruction
source /opt/intel/computer_vision_sdk/bin/setupvars.sh
./samples/shell/object_detection_and_transcode.sh
```

## 5.2. Use TensorFlow models <a name="use-tensorflow-models"></a>
### Example 1. Run object detection with yolov3 model
You can find more detailed instructions [here](https://docs.openvinotoolkit.org/2019_R1/_docs_MO_DG_prepare_model_convert_model_tf_specific_Convert_YOLO_From_Tensorflow.html), but here is the fast way:
```sh
git clone https://github.com/mystic123/tensorflow-yolo-v3.git ~/gva/data/models/non_ir/yolov3  # download yolov3
cd ~/gva/data/models/non_ir/yolov3
git checkout ed60b90  # choose particular commit
wget https://raw.githubusercontent.com/pjreddie/darknet/master/data/coco.names  # download coco labels 
wget https://pjreddie.com/media/files/yolov3.weights  # download weights

# convert weights
python3 convert_weights_pb.py --class_names coco.names --data_format NHWC --weights_file yolov3.weights --size 416

# convert model
cd ~/gva/dldt/model-optimizer  # was cloned on step 5.1 of current instruction
python3 mo.py --framework tf --input_model ~/gva/data/models/non_ir/yolov3/frozen_darknet_yolov3_model.pb --tensorflow_use_custom_operations_config ~/gstreamer-plugins/samples/model_optimizer_configs/yolo_v3.json --input_shape [1,416,416,3] --data_type=FP32 -o ~/gva/data/models/common/yolov3-fp32

rm -rf ~/gva/data/models/non_ir/yolov3  # delete yolov3 in TensorFlow format

# Run object detection sample
cd ~/gva/gstreamer-plugins  # was cloned on step 2.1 of current instruction
source /opt/intel/computer_vision_sdk/bin/setupvars.sh
./samples/cpp/object_detection_demo_yolov3_async
```