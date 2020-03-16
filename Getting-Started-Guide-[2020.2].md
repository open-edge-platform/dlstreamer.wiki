# Table of contents
1.&nbsp;&nbsp;[Introduction](#introduction)  
2.&nbsp;&nbsp;[Install Gstreamer* Video Analytics plugin](#install-gstreamer-video-analytics-plugin)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1.&nbsp;&nbsp;[Install in Docker* image](#install-in-docker-image)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2.&nbsp;&nbsp;[Install on host machine](#install-on-host-machine)  
3.&nbsp;&nbsp;[Acquire data and sources](#acquire-data-and-sources)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.&nbsp;&nbsp;[Clone Gstreamer* Video Analytics repository](#clone-gstreamer-video-analytics-repository)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.&nbsp;&nbsp;[Download models in IR format](#download-models)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.&nbsp;&nbsp;[Prepare video files](#prepare-video-files)  
4.&nbsp;&nbsp;[Run samples](#run-samples)   

# 1. Introduction <a name="introduction"></a>

This Getting Started Guide provides detailed instructions on how to start working with GStreamer* Video Analytics (GVA) plugin, which is part of OpenVINO<sup>&#8482;</sup> Toolkit's DL Streamer component.
The GVA plugin contains multiple GStreamer elements to construct various pipelines. Some elements can run inference operations (detection, classification, tracking), other elements can output inference results to screen (for instance, as overlay on top of the video) or file or publish results to popular message brokers (Kafka* or MQTT*).  

This guide is divided in the following sections:

<b>[Install Gstreamer Video Analytics plugin](#install-gstreamer-video-analytics-plugin)</b> describes how to install GVA plugin on a Docker image or host machine. If you choose Docker image, you can either build it by yourself or download the pre-built version. If you choose host machine, you can either build GVA plugin from source or install it using OpenVINO Toolkit installer.

<b>[Acquire models and videos](#acquire-data-and-sources)</b> describes how to get the CNN (Convolutional Neural Network) models in IR (Intermediate Representation) format as requried by GVA plugin and the sample input videos for running the samples. 

<b>[Run samples](#run-samples)</b> describes how to run the samples provided with GVA plugin using the sample videos in section 3. For Docker image, the folders including video files and model files are mounted from host and environment variables are set; for host machine, only environment variables are set.

# 2. Install Gstreamer Video Analytics plugin <a name="install-gstreamer-video-analytics-plugin"></a>

There are two options to install GVA plugin:

* <b>[Install in Docker image](#install-in-docker-image)</b>: Installation of GVA plugin and its dependencies will be performed in a docker image on the host. The host machine environment will not be mofidied; GVA plugin will be used from inside a running docker container. 
* <b>[Install on host machine](#install-on-host-machine)</b>: GVA plugin and its dependencies will be installed directly on the device. Installation process may take more time.

## 2.1. Install in Docker image <a name="install-in-docker-image"></a>

### 2.1.1. Install [Docker CE](https://docs.docker.com/install/)

### 2.1.2. Build Docker image from sources <a name="build-docker-image-from-sources"></a>


Please follow the instructions to install [Intel® Distribution of OpenVINO<sup>&#8482;</sup> Toolkit for Linux from a Docker image](https://docs.openvinotoolkit.org/latest/_docs_install_guides_installing_openvino_docker_linux.html). The Docker image also contains DL Streamer - GVA plugin.

### 2.1.3. Run Docker image <a name="run-docker-image"></a>

**TODO: Please provide instructions for running OpenVINO Docker.**

After command `docker run`, you should be inside the Docker image with GVA plugin installed; now go to <b>[Acquire models and videos](#acquire-data-and-sources)</b>.

<b>Note:</b> If you want to use video from web camera as an input in sample `face_detection_and_classification.sh` you should mount the device with this command (add this command when running the container):   
```sh
-v /dev/video0:/dev/video0
```

## 2.2. Install on host machine <a name="install-on-host-machine"></a>
There are two ways to get the binary package:
* Install using OpenVINO Toolkit installer (recommended)
* Build GVA source and install

<b>Note:</b> For using the preview features, you must build from source and install.

<b>TODO: update based on preview feature strategy</b>
### 2.2.1. Install OpenVINO Toolkit<a name="install-openvino-toolkit"></a>

Please register and download [Intel® Distribution of OpenVINO<sup>&#8482;</sup> Toolkit for Linux](https://software.intel.com/en-us/openvino-toolkit/choose-download/free-download-linux) and then isntall it by following the OpenVINO [installation guide](http://docs.openvinotoolkit.org/2020.1/_docs_install_guides_installing_openvino_linux.html). During installation, make sure to include 'DL Streamer' component if you choose customizable package.

### 2.2.2. Build GVA source and install <a name="build-gva-source"></a>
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

#### Download and install OpenVINO<sup>&#8482;</sup> Toolkit
Please register and download the latest version of [OpenVINO<sup>&#8482;</sup> Toolkit for Linux*](https://software.seek.intel.com/openvino-toolkit). While selecting download options,  choose customizable package. Then, follow OpenVINO [installation guide](http://docs.openvinotoolkit.org/2020.1/_docs_install_guides_installing_openvino_linux.html) and make sure to <b>exclude OpenVX*, Intel® Media SDK and DL Streamer</b> components.

#### Install OpenVINO<sup>&#8482;</sup> Toolkit dependencies
After successful installation you should get root folder /opt/intel/openvino (if you did not change it during OpenVINO<sup>&#8482;</sup> Toolkit installation). 
Navigate to this folder and install dependencies:
```sh
cd /opt/intel/openvino/install_dependencies/
sudo -E ./install_openvino_dependencies.sh
```

#### Install OpenCL<sup>&#8482;</sup>
Check if OpenCL<sup>&#8482;</sup> drivers are installed:
```sh
clinfo
```
If output message includes "Number of platforms: 0", the driver is not installed yet, so go [here](https://github.com/intel/compute-runtime/releases/) and install the latest available OpenCL<sup>&#8482;</sup> drivers version.

#### Setup OpenVINO<sup>&#8482;</sup> Toolkit environment variables into current shell
```sh
source /opt/intel/openvino/bin/setupvars.sh
```

#### Clone Gstreamer Video Analytics repository <a name="clone-gstreamer-video-analytics-repository"></a>
```sh
mkdir -p ~/gva
# Download GVA repository
git clone https://github.com/opencv/gst-video-analytics ~/gva/gst-video-analytics
cd ~/gva/gst-video-analytics
git submodule init
git submodule update
```
#### Install Media Driver, GStreamer, GStreamer VA-API from PPA
Install dependencies:
```sh
cd ~/gva/gst-video-analytics/scripts  
./install_dependencies.sh
```

#### Check components installation
Before proceeding further, <b>please reboot your machine.</b>
After the reboot please check components installation as shown below. 

* Check OpenCL<sup>&#8482;</sup>:  
   ```sh
   clinfo
   ```
The output should include "Number of platforms: x", where "x" is a non-zero integer. 
* Check VA-API:  
   Run vainfo and check that iHD driver is found and initialized successfully  
   ```sh
   cd ~/gva/gst-video-analytics/scripts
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

#### Install message brokers [OPTIONAL]
Installation of message brokers will enable capability of `gvametapublish` element to publish inference results to Kafka or MQTT. Note that `gvametapublish` element will be able to publish inference results to file even if you skip this step. 
Run following script to install it:  
  
```sh
cd ~/gva/gst-video-analytics/scripts/
./install_metapublish_dependencies.sh
```

#### Build GVA plugin
With all dependencies installed, proceed to build GVA plugin:

```sh
source /opt/intel/openvino/bin/setupvars.sh

# build GVA plugin
mkdir ~/gva/gst-video-analytics/build
cd ~/gva/gst-video-analytics/build
cmake ..
make -j8

# export environment variables
export MODELS_PATH=~/gva/data/models/intel:~/gva/data/models/common  # to run samples
export GST_PLUGIN_PATH=$GST_PLUGIN_PATH:~/gva/gst-video-analytics/build/intel64/Release/lib  # for GVA elements to be available system-wide
```
<b>Note:</b> the commands in "export environment variables" section are required each time to use GVA plugin. To set these environment variables automatically, you can add these commands to file `~/.bashrc`.

The manual installation on the host machine may have environment issues; if this happens, please consider other ways we recommend - <b>[Install in Docker image](#install-in-docker-image)</b>.

Also, you can create an issue on GitHub [here](https://github.com/opencv/gst-video-analytics/issues).

# 3. Acquire models and videos <a name="acquire-data-and-sources"></a>

In order to run the samples, you need input videos and models. The following steps will guide you through acquiring both.

First, create directories to store the data:
```sh
mkdir -p ~/gva/data/models/intel
mkdir -p ~/gva/data/models/common
mkdir -p ~/gva/data/video
```

## 3.2. Download models in IR format <a name="download-models"></a>
The GVA plugin uses OpenVINO Deep Learning [Inference Engine](https://software.intel.com/en-us/articles/OpenVINO-InferEngine) as a back-end for getting deep learning inference. The Inference Engine accepts CNN models converted into Intermediate Representation (IR) format, using OpenVINO Deep Learning [Model Optimizer](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_Deep_Learning_Model_Optimizer_DevGuide.html), as an input. You may train your own CNN model and convert it in IR format or leverage free pre-trained models from [Open Model Zoo](https://github.com/opencv/open_model_zoo) (OMZ). OMZ provides [Model Downloader](https://docs.openvinotoolkit.org/2020.1/_tools_downloader_README.html) tool for downloading the IR models, which then can be readily used with GVA elements. Please use the following commands to download:

```sh
# Download OMZ to have Model Downloader
git clone https://github.com/opencv/open_model_zoo.git ~/gva/open_model_zoo

# Download models listed in intel_models_for_samples.LST into ~/gva/data/models/intel folder
cd ~/gva/open_model_zoo/tools/downloader
python3 downloader.py --list ~/gva/gst-video-analytics/samples/model_downloader_configs/intel_models_for_samples.LST -o ~/gva/data/models
```
 Please note that each IR model consists of two files:

* an .xml file that describes the topology and
* a .bin file that contains the weights
## 3.3. Prepare video files <a name="prepare-video-files"></a>

If you provide your own video file as an input, please make sure that it is in h264 or mp4 format. You can also download and use freely licensed content from the websites such as [Pexels](https://www.pexels.com/videos). Any video with cars, pedestrians, humans, human faces can be used with the samples. After downloading a video file, you can use the following command and copy the downloaded video file to the directory `~/gva/data/video`:
```sh
# uncomment below and use with appropriate videos path
# cp <path/to/downloaded/videos/folder>/* ~/gva/data/video
```

# 4. Run samples <a name="run-samples"></a>
Before running samples, let’s confirm that your environment is properly configured
## GVA plugin installation check
Check the environment:
   ```sh
   env | grep MODELS_PATH  # should output one ore more directories. Check that these directories contain models as expected
   ```
Check GVA plugin installation:
   ```sh
   gst-inspect-1.0 | grep gva  # should output GVA elements like gvadetect, gvaclassify, etc.
   ```
The last command should output GVA elements like `gvadetect`, `gvaclassify`, etc. If not, the environment is not ready to run samples. Please check if the folders set by `GST_PLUGIN_PATH` variable and the content in these folders with GVA plugin `.so` files exist.

## Run samples
Please use the following commands to run the samples:

```sh
cd ~/gva/gst-video-analytics  # if gst-video-analytics repo was cloned in section 2.2.2
OR
cd  /opt/intel/openvino/data_processing/dl_streamer # if DL Streamer was installed using OpenVINO Toolkit installer in step 2.2.1

source /opt/intel/openvino/bin/setupvars.sh

# The following command will run the sample with the URI video from https://github.com/intel-iot-devkit/sample-videos
./samples/cpp/face_attributes/build_and_run.sh  # C++ samples

# If you want to provide a video file, you need to enter the name of your video instead of <your-video> below:
./samples/cpp/face_attributes/build_and_run.sh <your-video>  # C++ samples

cd ./samples/shell/face_detection_and_classification

# The following command will run the sample with the URI video from https://github.com/intel-iot-devkit/sample-videos
./face_detection_and_classification.sh   # shell samples 

# If you want to provide a video file, you need to enter the name of your video instead of <your-video> below:
./face_detection_and_classification.sh <your-video>   # shell samples 
```
The output video will display bounding boxes around faces detected and recognized attributes on the faces.

Sample `face_detection_and_classification.sh` supports input from web camera as well. To try this feature, please run:  
```sh
./face_detection_and_classification.sh /dev/video0
```

There are more samples available in sub-directory gst-video-analytics/samples. 

<b>Note:</b> 
* Always make sure to configure OpenVINO<sup>&#8482;</sup> Toolkit environment variables with file "setupvars.sh" before running samples:
```sh
source /opt/intel/openvino/bin/setupvars.sh
```
* Some samples require converting of models, and these steps are described [here](GStreamer%20Video%20Analytics%20Advanced%20Usage%20Tutorial#convert-convolutional-neural-network-cnn-models-to-intermediate-representation-ir-for-gva-pipelines) 


## Next Step

[GStreamer Video Analytics Tutorial](GStreamer%20Video%20Analytics%20Tutorial)

```sh
* Other names and brands may be claimed as the property of others.
```