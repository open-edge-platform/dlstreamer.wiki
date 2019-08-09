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
The GVA plugin contains multiple GStreamer elements to construct various pipelines. Some elements can run inference operations (detection, classification, identification), other elements can output inference results to screen (for instance, as overlay on top of the video) and dump results to file or publish results to popular message brokers (Kafka or MQTT).  
Consider a simple GStreamer pipeline:
```sh
gst-launch-1.0 filesrc location=cut.mp4 ! decodebin ! videoconvert ! gvadetect model=face-detection-adas-0001.xml ! gvaclassify model=emotions-recognition-retail-0003.xml model-proc=emotions-recognition-retail-0003.json ! gvawatermark ! ximagesink sync=false
```
This pipeline shows the usage of standard GStreamer plugins `filesrc`, `decodebin` and `videoconvert` which load, decode and convert video file `cut.mp4` to the format suitable for GVA elements. 
*  GVA element `gvadetect` uses provided `model` to perform detection on each frame of the video file `cut.mp4`. `gvadetect` generates regions of interest (ROIs) - a list of regions where detection happened. These ROIs are used by the the next GVA element in the pipeline - `gvaclassify`. 
*  GVA element `gvaclassify` uses provided `model` and `model-proc` to classify on each ROIs on video frame. `model-proc` is a json file which configures output layer name and labels list. `gvaclassify` refers to this file to interpret the results correctly. 
*  GVA element `gvawatermark` visualizes detection and classification results on top of a playing video. Results can be seen in the picture below.
<div align="center"><img src="https://user-images.githubusercontent.com/26006277/58331727-6d683d00-7e42-11e9-8659-76a1f4d1c8fa.png" width=900/></div>

This article is divided into the following sections:

Paragraph 2 <b>[Acquire data and sources](#acquire-data-and-sources)</b> describes what data to prepare on host machine. GVA plugin uses Intel<sup>&reg;</sup> inference engine which uses CNN (Convolutional Neural Network) models in IR (Intermediate Representation) format. IR format includes a pair of files: .xml for describing topology and .bin containing weights. The input video files will be also required.

Paragraph 3 <b>[Install Gstreamer Video Analytics plugin](#install-gstreamer-video-analytics-plugin)</b> describes two options to install GVA plugin: on a docker image or on host machine. If you choose docker image, you can either build it by yourself or download the pre-built version. If you choose host machine, you will need to build GVA plugin from source.

Paragraph 4 <b>[Run samples](#run-samples)</b> describes how to run samples. The data preparation for this section is described in section 2. For docker image, the folders including video files and model files are mounted from host and environment variables are set; for host machine, only environment variables are set.

Paragraph 5 <b>[Advanced usage](#advanced-usage)</b> describes more GVA plugin samples. It will show examples of how to convert the original CNN models in Caffe and TensorFlow into IR format by OpenVINO<sup>&#8482;</sup> Toolkit's [Model Optimizer](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_prepare_model_convert_model_Converting_Model.html). The converted models will be used by the GVA inference elements.

# 2. Acquire data and sources <a name="acquire-data-and-sources"></a>

First, define you workspace path and create directories to store the data:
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
cd ~/gva/open_model_zoo/tools/downloader
python3 downloader.py --list ~/gva/gstreamer-plugins/samples/model_downloader_configs/intel_models_for_samples.LST -o ~/gva/data/models/intel
```
The above commands will download several models in IR format which are ready to be used with GVA elements and which are required for samples to run. 

## 2.3. Prepare video files <a name="prepare-video-files"></a>
GVA plugin is not distributed with any video files. Make sure videos are in h264 or mp4 format. You can supply your own or use freely licensed content from sites like [Pexels](https://www.pexels.com/videos). Any video with cars, pedestrians, humans, human faces can be used. Refer to following commands to copy downloaded video files to `~/gva/data/video` directory:
```sh
# uncomment below and use with appropriate videos path
# cp <path/to/downloaded/videos/folder>/* ~/gva/data/video
```

# 3. Install Gstreamer Video Analytics plugin <a name="install-gstreamer-video-analytics-plugin"></a>

There are two options to install GVA plugin:

* <b>[Install in docker image](#install-in-docker-image)</b> (recommended). Installation of GVA plugin and its dependencies will be performed in a docker image on the host. Host environment will not be mofidied; GVA plugin will be used from inside a running docker container. 
* <b>[Install on host machine](#install-on-host-machine)</b> GVA plugin and its dependencies will be installed and built directly on host. This will modify the host system. Installation process will take more time.

## 3.1. Install in docker image <a name="install-in-docker-image"></a>

### 3.1.1. Install [Docker CE](https://docs.docker.com/install/)

### 3.1.2. Acquire docker image
There are two options to install:
* <b>[Build docker image from sources](#build-docker-image-from-sources)</b>. It might take some time to complete the whole build process. 
* <b>[Download pre-built docker image](#download-pre-built-docker-image)</b>. This option has binary GVA plugin ready to use, so takes not much time.

#### Build docker image from sources <a name="build-docker-image-from-sources"></a>
Run the following commands to start build process:
```sh
cd ~/gva/gstreamer-plugins/docker  # was cloned on step 2.1 of current instruction
./build_docker_image.sh
```
The build process runs automatically. It will build docker image `gstreamer-plugins:latest`.  
When build process is completed, go to <b>[Run docker image](#run-docker-image)</b>

#### Download pre-built docker image <a name="download-pre-built-docker-image"></a>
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
Then follow [these steps](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/wikis/Secure-docker-registry) to fix the certification issue and try again. If it doesn't help, please try other installing alternatives: <b>[Build docker image from sources](#build-docker-image-from-sources)</b>.  
If download of pre-built image is successfull, go to <b>[Run docker image](#run-docker-image)</b>

### 3.1.3. Run docker image <a name="run-docker-image"></a>

Validate docker image `gstreamer-plugins:latest`:
```sh
docker images | grep gstreamer-plugins | grep latest
```
This command will return a line with image `gstreamer-plugins:latest` description. 
If the image is absent in your output, please take a step back to [Install in docker image](#install-in-docker-image).  
If validation is successfull, the docker image is ready to run. There are two options to run the docker image:
* <b>[Run docker image with command](#run-docker-container-with-command)</b>
* <b>[Run docker image with script](#run-docker-container-with-script)</b>

#### Run docker image with command <a name="run-docker-image-with-command"></a>
Some GVA plugin samples use display, so the following command should be used to connect the host's system X server from the docker image:
```sh
xhost local:root
```

Run container:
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
Here is the meaning of some options in the command:
* Option `--privileged` is required for docker container to access the host system's GPU
* Option `--net=host` provides host network access to container. It is needed for correct interaction with X server
* Files `~/.Xauthority` and `/tmp/.X11-unix` mapped to the container are needed to ensure smooth authentication with X server
* `-v` instances are needed to map host system directories inside docker container
* `-e` instances set docker container environment variables. Samples need them some of them set correctly to operate. Proxy variables are needed if host is behind firewall.

After command `docker run`, you should be inside the docker image with GVA plugin installed; now go to <b>[Run samples](#run-samples)</b>.

<b>Note:</b> if you want to use video from web camera as an input in sample `face_detection_and_classification.sh` you should mount the device with this command (add this command when running the container):   
```sh
-v /dev/video0:/dev/video0
```
Now you can run the sample with video from web camera:  
```sh
./face_detection_and_classification.sh /dev/video0
```
#### Run docker image with script <a name="run-docker-image-with-script"></a>

Run help message and print the script usage:
```sh
cd ~/gva/gstreamer-plugins/docker  
./run_docker_container.sh -h  # call help
```
Example output:
```sh
usage: sudo ./run_docker_container.sh [--video-examples-path=<path>]
[--intel-models-path=<path>] [--models-path=<path>] [--image-name=<name>]
```
Run script:
```sh
cd ~/gva/gstreamer-plugins/docker  # essential
export DATA_PATH=~/gva/data  # essential
sudo ./run_docker_container.sh --video-examples-path=$DATA_PATH/video --intel-models-path=$DATA_PATH/models/intel --models-path=$DATA_PATH/models/common --image-name=gstreamer-plugins:latest
```
After running the script, you should be inside the docker image with GVA plugin installed. Now go to <b>[Run samples](#run-samples)</b>.

## 3.2. Install on host machine <a name="install-on-host-machine"></a>
The instruction of this section is validated on Ubuntu 18.04

### Build dependencies
Please install the required system packages:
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

#### Download and install OpenVINO<sup>&#8482;</sup> Toolkit 2019 R2
Please register and download [2019 R2](https://software.seek.intel.com/openvino-toolkit) OpenVINO<sup>&#8482;</sup> Toolkit for Linux. At the installation wizard, you will be offered 2 installation options. Please choose customizable package. When choosing components to install, <b>exclude OpenVX and MediaSDK</b>. After this, keep the default installation settings and start the installation process. 
When installation finishes, you will be redirected to the OpenVINO<sup>&#8482;</sup> Toolkit Installation Guide. You may return to this Getting Started Guide to continue GVA plugin installation process.

Now please run the installation script:
```sh
sudo ./install_GUI.sh
```

#### Install OpenVINO<sup>&#8482;</sup> Toolkit dependencies
After successful installation you should get root folder /opt/intel/openvino (if you did not change it during OpenVINO<sup>&#8482;</sup> Toolkit installation). 
Navigate to this folder and install dependencies:
```sh
cd /opt/intel/openvino/install_dependencies/
sudo -E ./install_openvino_dependencies.sh
```

#### Install OpenCL
Check if OpenCL drivers are installed:
```sh
clinfo
```
If output message includes "Number of platforms: 0", the driver is not installed yet, so go [here](https://github.com/intel/compute-runtime/releases/) and install the latest available OpenCL drivers version.

#### Setup OpenVINO<sup>&#8482;</sup> Toolkit environment variables into current shell:
```sh
source /opt/intel/openvino/bin/setupvars.sh
```

#### Install Media Driver, GStreamer, GStreamer VA-API from PPA
Install dependencies:
```sh
cd ~/gva/gstreamer-plugins/scripts  
./install_dependencies.sh
```

#### Check components installation
Before proceeding further, <b>please reboot your machine.</b>
After the reboot please check components installation as shown below. 

* Check OpenCL:  
   ```sh
   clinfo
   ```
The output should include "Number of platforms: x", where "x" is a non-zero integer. 
* Check VA-API:  
   Run vainfo and check that iHD driver is found and initialized successfully  
   ```sh
   cd ~/gva/gstreamer-plugins/scripts  # was cloned on step 2.1 of current instruction
   source ./setup_env.sh
   vainfo
   ```
   
The output shouldn't contain any error messages, iHD driver must be found. If no errors occur, please proceed further to the next step.

If you receive error message like the one below, please reboot your machine and try again.  
   ```
   libva info: va_openDriver() returns -1
   vaInitialize failed with error code -1 (unknown libva error), exit
   ```
If you receive any other errors, please retry installation process. If it's not even after re-installation, please submit an issue for support on GitHub [here](https://github.com/opencv/gst-video-analytics/issues)

### Install message brokers [OPTIONAL]
Installation of message brokers will enable capability of `gvametapublish` element to publish inference results to Kafka or MQTT. Note that `gvametapublish` element will be able to publish inference results to file even if you skip this step. 
Run following script to install it:  
  
```sh
cd ~/gva/gstreamer-plugins/scripts/  # was cloned on step 2.1 of current instruction
./install_metapublish_dependencies.sh
```
### Build GVA plugin
With all dependencies installed, proceed to build GVA plugin:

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
<b>Note:</b> the commands in "export environment variables" section are required each time to use GVA plugin. To set these environment variables automatically, you can add these commands to file `~/.bashrc`.

The manual installation on the host machine may have environment issues; if this happens, please consider other ways we recommend - <b>[Install in docker image](#install-in-docker-image)</b>.

Also, you can create an issue on GitHub [here](https://github.com/opencv/gst-video-analytics/issues).

# 4. Run samples <a name="run-samples"></a>
Before running samples, let’s confirm that your environment is properly configured
## GVA plugin installation check
Check the environment:
   ```sh
   env | grep MODELS_PATH  # should output one ore more directories. Check that these directories contain models as expected
   env | grep VIDEO_EXAMPLES_DIR  # should output directory. Check that this directory contains videos as expected
   ```
Check GVA plugin installation:
   ```sh
   gst-inspect-1.0 | grep gva  # should output GVA elements like gvadetect, gvaclassify, etc.
   ```
The last command should output GVA elements like `gvadetect`, `gvaclassify`, etc. If not, the environment is not ready to run samples. Please check if the folders set by `GST_PLUGIN_PATH` variable and the content in these folders with GVA plugin `.so` files exist.

## Run samples
Use the following command to run the basic samples:

```sh
cd ~/gva/gstreamer-plugins  # was cloned on step 2.1 of current instruction
source /opt/intel/openvino/bin/setupvars.sh

# Here and further, running samples, you need to enter the name of your video instead of "your-video".
./samples/shell/face_detection_and_classification.sh $VIDEO_EXAMPLES_DIR/your-video   # shell samples. 
```
```sh
./samples/cpp/face_attributes/build_and_run.sh $VIDEO_EXAMPLES_DIR/your-video  # C++ samples
```
When running sample, a video with object detection and attributes recognition (bounding boxes around faces with recognized attributes) should be played.

Sample `face_detection_and_classification.sh` supports input from web camera. To try this feature, please run:  
```sh
./face_detection_and_classification.sh /dev/video0
```

Folder ~/gva/gstreamer-plugins (was cloned during step 2.1) should include a list of shell samples in sub-directory ~/gva/gstreamer-plugins/samples/shell which is described in README.md file. You can also check this document [online](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/blob/master/samples/shell/README.md).


<b>Note:</b> 
* Always make sure to configure OpenVINO<sup>&#8482;</sup> Toolkit environment variables with file "setupvars.sh" before running samples:
```sh
source /opt/intel/openvino/bin/setupvars.sh
```
* To run the following samples, go to [Advanced usage](#advanced-usage)

# 5. Advanced usage <a name="advanced-usage"></a>
The examples in this section include extra steps to download the original model from public site and convert it to IR format for usage by the GVA plugin. This shows how to use GVA plugin in real scenario. 
* Git clone [Model Optimizer](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_Deep_Learning_Model_Optimizer_DevGuide.html):

```sh
git clone https://github.com/opencv/dldt.git ~/gva/dldt  # contains folder model-optimizer
```
* Setup environment using [Installation instructions](https://github.com/opencv/dldt/blob/2018/model-optimizer/README.md)  

* Install Tensorflow v<b>1.12.0</b>:
```sh
pip install tensorflow==1.12.0 --upgrade
```
## 5.1. Use Caffe models <a name="use-caffe-models"></a>
### Example 1. Run object detection with ssd300 model
```sh
mkdir -p ~/gva/data/models/non_ir/ssd300  # to hold downloads
cd ~/gva/open_model_zoo/tools/downloader  # was cloned on step 2.2 of current instruction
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
source /opt/intel/openvino/bin/setupvars.sh
./samples/shell/object_detection_ssd.sh $VIDEO_EXAMPLES_DIR/your-video
```

### Example 2. Run object detection with mobilenet-ssd model
```sh
mkdir -p ~/gva/data/models/non_ir/mobilenet-ssd  # to hold downloads
cd ~/gva/open_model_zoo/tools/downloader  # was cloned on step 2.2 of current instruction
python3 downloader.py --name mobilenet-ssd -o ~/gva/data/models/non_ir/mobilenet-ssd  # download mobilenet-ssd

# convert model
cd ~/gva/dldt/model-optimizer  # was cloned on step 5.1 of current instruction
python3 mo.py --framework caffe --input_model ~/gva/data/models/non_ir/mobilenet-ssd/object_detection/common/mobilenet-ssd/caffe/mobilenet-ssd.caffemodel --input_proto ~/gva/data/models/non_ir/mobilenet-ssd/object_detection/common/mobilenet-ssd/caffe/mobilenet-ssd.prototxt --data_type FP32 --mean_values data[127.5,127.5,127.5] --scale_values data[127.50223128904757] --output_dir ~/gva/data/models/common/mobilenet-ssd-fp32/

rm -rf ~/gva/data/models/non_ir/mobilenet-ssd  # delete mobilenet-ssd in Caffe format

# run object detection sample
cd ~/gva/gstreamer-plugins  # was cloned on step 2.1 of current instruction
source /opt/intel/openvino/bin/setupvars.sh
./samples/shell/object_detection_and_transcode.sh $VIDEO_EXAMPLES_DIR/your-video
```

## 5.2. Use TensorFlow models <a name="use-tensorflow-models"></a>
### Example 1. Run object detection with yolov3 model
You can find more detailed instructions [here](https://docs.openvinotoolkit.org/2019_R2/_docs_MO_DG_prepare_model_convert_model_tf_specific_Convert_YOLO_From_Tensorflow.html), but here is the quick way:
```sh
git clone https://github.com/mystic123/tensorflow-yolo-v3.git ~/gva/data/models/non_ir/yolov3  # download yolov3
cd ~/gva/data/models/non_ir/yolov3
git checkout ed60b90  # choose particular commit
wget https://raw.githubusercontent.com/pjreddie/darknet/master/data/coco.names  # download coco labels 
wget https://pjreddie.com/media/files/yolov3.weights  # download weights

# convert weights
python3 convert_weights_pb.py --class_names coco.names --data_format NHWC --weights_file yolov3.weights --size 416

# convert model
cd ~/gva/dldt/model-optimizer  # was cloned on step 5 of current instruction
python3 mo.py --framework tf --input_model ~/gva/data/models/non_ir/yolov3/frozen_darknet_yolov3_model.pb --tensorflow_use_custom_operations_config ~/gva/gstreamer-plugins/samples/model_optimizer_configs/yolo_v3.json --input_shape [1,416,416,3] --data_type=FP32 -o ~/gva/data/models/common/yolov3-fp32

rm -rf ~/gva/data/models/non_ir/yolov3  # delete yolov3 in TensorFlow format

# Run object detection sample
cd ~/gva/gstreamer-plugins  # was cloned on step 2.1 of current instruction
source /opt/intel/openvino/bin/setupvars.sh
./samples/cpp/object_detection_demo_yolov3_async/build_and_run.sh $VIDEO_EXAMPLES_DIR/your-video
```