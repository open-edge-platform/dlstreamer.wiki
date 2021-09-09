The `DL Streamer` (GStreamer Video Analytics Plugin) is part of the [Intel&reg; Distribution of OpenVINO<sup>&#8482;</sup> Toolkit](https://software.intel.com/en-us/openvino-toolkit). The easiest way to install `DL Streamer` is by installing the latest [release package](https://software.intel.com/en-us/openvino-toolkit/choose-download/free-download-linux) of OpenVINO™ Toolkit. If you prefer containerized development or runtime environment based on Docker, the `DL Streamer` is also available in [ubuntu18_data_dev](https://hub.docker.com/r/openvino/ubuntu18_data_dev) or [ubuntu18_data_runtime](https://hub.docker.com/r/openvino/ubuntu18_data_runtime) docker image containers.

Alternatively, you can build `DL Streamer` from the source code provided in this repository, either building directly on host system, or as a Docker image.

The following table summarizes installation options. You can find detailed instructions for each installation option by following the links in the first or second column of the table.

Option | Instructions link | Package link | Supported OS | Environment setup | Notes |
-|-|-|-|-|-|
[#1](#openvino-package-install) | [OpenVINO™ Toolkit release package installation](#openvino-package-install) | [Download link](https://software.intel.com/en-us/openvino-toolkit/choose-download/free-download-linux) | Ubuntu 18.04,<br>Ubuntu 20.04,<br>CentOS 7 | source /opt/intel/openvino_2021/<br>bin/setupvars.sh | **Recommended**, installs all binaries on host system, including validated GStreamer version
[#2](#openvino-docker-image) | [OpenVINO™ Toolkit docker image guide](#openvino-docker-image) | [ubuntu18_data_dev](https://hub.docker.com/r/openvino/ubuntu18_data_dev) or [ubuntu18_data_runtime](https://hub.docker.com/r/openvino/ubuntu18_data_runtime)| Any Linux OS as host system | not needed | **Recommended** for containerized environment; and when host OS is not supported by OpenVINO™ Toolkit installer
[#3](#install-on-host-machine) | [How to compile DL Streamer from sources on host system](#install-on-host-machine) | Clone this repository | Ubuntu 18.04,<br>Ubuntu 20.04,<br>CentOS 7 | source /opt/intel/openvino_2021/<br>bin/setupvars.sh | If you want to build DL Streamer from source code on host system
[#4](#install-in-docker-image) | [How to compile DL Streamer as Docker image](#install-in-docker-image) | Clone this repository | Any Linux OS as host system | not needed | If you want to build Docker image from DL Streamer source code and run as container

# Option #1: Install DL Streamer as part of OpenVINO™ Toolkit installation package <a name="openvino-package-install"></a>

### Steps:
1. Download [OpenVINO™ Toolkit package](https://software.intel.com/en-us/openvino-toolkit/choose-download/free-download-linux).
2. Install by following the instructions in [OpenVINO™ Toolkit Installation Guide](https://docs.openvinotoolkit.org/latest/openvino_docs_install_guides_installing_openvino_linux.html).
3. Run the following command after installation to setup OpenVINO™ Toolkit and DL Streamer development environments:
   ```sh
   source /opt/intel/openvino_2021/bin/setupvars.sh
   ```
4. You can find DL Streamer samples in folder `/opt/intel/openvino_2021/data_processing/dl_streamer/samples` (assuming OpenVINO™ Toolkit installed into default folder).
5. Before using the DL Streamer samples, run the script `download_models.sh` (located in `samples` folder) to download the models required for samples.
6. [OPTIONAL] To enable execution of `gvawatermark` and `gvatrack` elements on GPU you should install runtime package of Intel® oneAPI DPC++/C++ Compiler. Please refer to [DPCPP Install Guide](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/DPCPP-Install-Guide) for installation instructions.
7. [OPTIONAL] See [Install on Alder Lake](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/Install-on-Alder-Lake) for 12th Gen Intel® Core™ processor (formerly Alder Lake) support.

# Option #2: Pull and run OpenVINO™ Toolkit docker image <a name="openvino-docker-image"></a>

### Steps
1. [Get Docker](https://docs.docker.com/get-docker/) for your host OS
2. Some DL Streamer samples use display. Hence, first run the following command to allow connection from Docker container to X server on host:
   ```sh
   xhost local:root
   ```

3. Then pull and run OpenVINO™ Toolkit container for development:
   ```sh
   docker run -it \
      --device /dev/dri:/dev/dri \
      -v ~/.Xauthority:/root/.Xauthority \
      -v /tmp/.X11-unix/:/tmp/.X11-unix/ \
      -e DISPLAY=$DISPLAY \
      -v /dev/bus/usb:/dev/bus/usb \
      --rm openvino/ubuntu18_data_dev:latest /bin/bash
   ```
   For deployment, you may download OpenVINO™ Toolkit runtime container with reduced size comparing to development container. Please note that this container does not have DL Streamer samples:
   ```sh
   docker run -it \
      --device /dev/dri:/dev/dri \
      -v ~/.Xauthority:/root/.Xauthority \
      -v /tmp/.X11-unix/:/tmp/.X11-unix/ \
      -e DISPLAY=$DISPLAY \
      -v /dev/bus/usb:/dev/bus/usb \
      --rm openvino/ubuntu18_runtime:latest /bin/bash
   ```

4. Inside Docker container for development, you can find DL Streamer samples in folder `/opt/intel/openvino/data_processing/dl_streamer/samples`

5. Before using the DL Streamer samples, run the script `download_models.sh` (located in `samples` folder) to download the models required for samples.

6. [OPTIONAL] To enable execution of `gvawatermark` and `gvatrack` elements on GPU you should install runtime package of Intel® oneAPI DPC++/C++ Compiler. Please refer to [DPCPP Install Guide](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/DPCPP-Install-Guide) for installation instructions.

7. [OPTIONAL] See [Install on Alder Lake](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/Install-on-Alder-Lake) for 12th Gen Intel® Core™ processor (formerly Alder Lake) support.

# Option #3: Compile DL Streamer from sources on host system <a name="install-on-host-machine"></a>

> **NOTE**: These instructions are verified on Ubuntu 18.04

### Step 1: Clone this repository
First, clone this repository into folder `~/intel/dlstreamer_gst`:
```sh
mkdir -p ~/intel
git clone https://github.com/openvinotoolkit/dlstreamer_gst.git ~/intel/dlstreamer_gst
cd ~/intel/dlstreamer_gst
```

### Step 2: Install dependencies
Please install the following required system packages:
```sh
sudo apt update && sudo apt install -y --no-install-recommends \
       wget \
       cpio \
       cmake \
       lsb-release \
       gcc \
       g++ \
       libpython3-dev \
       python-gi-dev \
       make \
       mesa-utils \
       ocl-icd-libopencl1 \
       clinfo \
       vainfo
```

### Step 3: Download and install Intel® Distribution of OpenVINO<sup>&#8482;</sup> Toolkit
Please register to download the latest version of [OpenVINO<sup>&#8482;</sup> Toolkit for Linux*](https://software.intel.com/content/www/us/en/develop/tools/openvino-toolkit/download.html).

For the installation recommended to follow the [OpenVINO™ Toolkit Installation Guide](https://docs.openvinotoolkit.org/latest/_docs_install_guides_installing_openvino_linux.html).

After successful OpenVINO™ Toolkit package installation, run the following commands to install OpenVINO™ Toolkit dependencies and enable OpenVINO™ Toolkit development environment:
```sh
sudo -E /opt/intel/openvino_2021/install_dependencies/install_openvino_dependencies.sh
source /opt/intel/openvino_2021/bin/setupvars.sh
```

### Step 4: Install OpenCL<sup>&#8482;</sup>
Check if OpenCL<sup>&#8482;</sup> drivers are already installed:
```sh
clinfo
```
If output message includes "Number of platforms: 0", the driver is not installed yet. Please run this command to install OpenCL<sup>&#8482;</sup> driver.
```sh
cd /opt/intel/openvino_2021/install_dependencies/
sudo -E ./install_NEO_OCL_driver.sh
```

### Step 5: Install DL Streamer dependencies
Install DL Streamer dependencies - Media Driver, GStreamer from PPA:
```sh
cd ~/intel/dlstreamer_gst/scripts
./install_dependencies.sh
```

### Step 6: Install Python dependencies
If you intend to use Python elements or samples, you need to install the necessary dependencies using the following commands:

* If you want to set up a local environment follow this step (skip to install all the dependencies globally):
   * Install the `virtualenv` tool to create isolated Python environments
      ```sh
      # you can install it within the global python interpreter
      python3 -m pip install virtualenv
      # or you can install it as a user package
      python3 -m pip install --user virtualenv
      ```
   * Create a virtual environment and activate it
      ```sh
      cd ~/intel/dlstreamer_gst
      virtualenv -p /usr/bin/python3 .env3 --system-site-packages
      source .env3/bin/activate
      ```

* Install Python requirements:
   ```sh
   cd ~/intel/dlstreamer_gst
   python3 -m pip install --upgrade pip
   python3 -m pip install -r requirements.txt
   ```

### Step 7: Check components installation
Before proceeding further, <b>please reboot your machine.</b>
After the reboot please check components installation as shown below.

* Check OpenCL<sup>&#8482;</sup>:
   ```sh
   clinfo
   ```
   The output should include "Number of platforms: x", where "x" is a non-zero integer.
* Check VA-API:
   Run vainfo and check that iHD driver is found and initialized successfully:
   ```sh
   vainfo
   ```

   The output shouldn't contain any error messages, iHD driver must be found. If no errors occur, please proceed further to the next step.

   If you receive error message like the one below, please reboot your machine and try again.<br>
   `libva info: va_openDriver() returns -1`<br>
   `vaInitialize failed with error code -1 (unknown libva error), exit`

   If you receive any other errors, please retry installation process.<br>If it's not even after re-installation, please submit an issue for support on GitHub [here](https://github.com/openvinotoolkit/dlstreamer_gst/issues).

### Step 8: Install message brokers [OPTIONAL]
Installation of message brokers will enable capability of `gvametapublish` element to publish inference results to Kafka or MQTT. Note that `gvametapublish` element will be able to publish inference results to file even if you skip this step.

Run following script to install the message brokers:

```sh
cd ~/intel/dlstreamer_gst/scripts/
sudo ./install_metapublish_dependencies.sh
```

In order to enable one of these message brokers in DL Streamer, corresponding key should be passed to cmake in configuration step.
To enable MQTT please pass `-DENABLE_PAHO_INSTALLATION=ON` option to cmake.
To enable Kafka please pass `-DENABLE_RDKAFKA_INSTALLATION=ON` option to cmake.


### Step 9: Install Intel® oneAPI DPC++/C++ Compiler  [OPTIONAL]
   Intel® oneAPI DPC++ Compiler will enable execution of `gvawatermark` and `gvatrack` elements on GPU. Please refer to [DPCPP Install Guide](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/DPCPP-Install-Guide) for installation instructions.

### Step 10: Build DL Streamer
With all dependencies installed, proceed to build DL Streamer:

```sh
# OpenVINO™ Toolkit environment
source /opt/intel/openvino_2021/bin/setupvars.sh

# cmake
mkdir ~/intel/dlstreamer_gst/build
cd ~/intel/dlstreamer_gst/build
cmake ..

# make
make -j8

# remove the DL Streamer files installed from OpenVINO™ Toolkit which might conflict with your build (assuming OpenVINO™ Toolkit installed into default folder)
sudo rm -r /opt/intel/openvino_2021/data_processing/dl_streamer/lib
sudo rm -r /opt/intel/openvino_2021/data_processing/dl_streamer/samples
sudo rm -r /opt/intel/openvino_2021/data_processing/dl_streamer/python/gstgva
sudo rm -r /opt/intel/openvino_2021/data_processing/dl_streamer/include/gst/videoanalytics

# create a symbolic links to the files from your build (assuming OpenVINO™ Toolkit installed into default folder)
sudo ln -s ~/intel/dlstreamer_gst/samples /opt/intel/openvino_2021/data_processing/dl_streamer/samples
sudo ln -s ~/intel/dlstreamer_gst/python/gstgva /opt/intel/openvino_2021/data_processing/dl_streamer/python/gstgva
sudo ln -s ~/intel/dlstreamer_gst/gst-libs/gst/videoanalytics /opt/intel/openvino_2021/data_processing/dl_streamer/include/gst/videoanalytics

# Setup DL Streamer environment
source ~/intel/dlstreamer_gst/scripts/setup_env.sh
```

To enable VA-API preprocessing of inference elements [gstreamer-vaapi-patch](https://github.com/openvinotoolkit/dlstreamer_gst/blob/master/patches/gstreamer-vaapi/README.md) must be installed. <br />
Also `ocl-icd-opencl-dev` and `opencl-clhpp-headers` packages should be installed before building with the following command:
```sh
sudo apt update && sudo apt install ocl-icd-opencl-dev opencl-clhpp-headers
```

Additionaly, cmake configuration parameter ENABLE_VAAPI must be enabled as follows:
```sh
cmake .. -DENABLE_VAAPI=ON
```

DL Streamer is now ready to use!

You can find samples in folder `~/intel/dlstreamer_gst/samples`. Before using the samples, run the script `download_models.sh` (located in `samples` folder) to download the models required for samples.

> **NOTE**: The environment variables are removed when you close the shell. As an option, you can set the environment variables in file `~/.bashrc` for automatic enabling.

> **NOTE**: The manual installation on the host machine may have environment issues; if this happens, please consider other ways we recommend - <b>[building Docker image with DL Streamer](#install-in-docker-image)</b>.
> Also, you can create an issue on GitHub [here](https://github.com/openvinotoolkit/dlstreamer_gst/issues).

### Step 11: [Optional] Alder Lake support
See [Install on Alder Lake](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/Install-on-Alder-Lake) for 12th Gen Intel® Core™ processor (formerly Alder Lake) support.

# Option #4: Compile DL Streamer as Docker image <a name="install-in-docker-image"></a>

### Step 1: Install Docker CE (if not installed)
Refer to [Docker installation documentation](https://docs.docker.com/install/)

### Step 2: Clone this repository
Clone this repository into folder `~/intel/dlstreamer_gst`:
```sh
mkdir -p ~/intel
git clone https://github.com/openvinotoolkit/dlstreamer_gst.git ~/intel/dlstreamer_gst
cd ~/intel/dlstreamer_gst
```

### Step 3: Build Docker image
Run the following command to build Docker image (you will need to get a downloadable link to the needed [OpenVINO™ Toolkit package for Linux*](https://software.seek.intel.com/openvino-toolkit)):
```sh
cd ~/intel/dlstreamer_gst/docker
# provide a link to the OpenVINO™ Toolkit package as a first argument
# if you want to build an image with a specific tag then provide it as a second argument (by default latest)
# if you want to use a docker registry then provide it as a third argument (in this case you should provide the tag as well)
./build_docker_image.sh <link> [tag] [registry]
```

It's also possible to build Docker image with `gvawatermark` and `gvatrack` elements supporting offload on GPU. This is achieved with Intel® oneAPI DPC++/C++ Compiler installation. Please see [DPCPP Install Guide](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/DPCPP-Install-Guide) for more details.

To enable that option, please run the following commands to build Docker image:
```sh
cd ~/intel/dlstreamer_gst/docker

docker build -f Dockerfile -t dl_streamer:<tag> \
    --build-arg http_proxy=$HTTP_PROXY \
    --build-arg https_proxy=$HTTPS_PROXY \
    --build-arg DOCKER_PRIVATE_REGISTRY=<registry> \
    --build-arg OPENVINO_URL=<link> \
    --build-arg OpenVINO_VERSION=<openvino_version> \
    --build-arg ENABLE_DPCPP_INSTALLATION=ON \
    ~/intel/dlstreamer_gst/
```
Here is the additional information and the meaning of some options in the docker build command:
* Option `-f` is name of the Dockerfile (Default is 'PATH/Dockerfile').
* Option `-t` is name and optionally a tag of the docker image in the 'name:tag' format. For example, you may set `dl_streamer:latest`.
* Argument `DOCKER_PRIVATE_REGISTRY` is needed, if you want to use a docker registry. Otherwise, you may don't set this option.
* Argument `OPENVINO_URL` is required parameter, that contains downloadable link to the needed OpenVINO™ Toolkit package for Linux.
* Argument `OpenVINO_VERSION` is version of your specified OpenVINO™ Toolkit package.
* Argument `ENABLE_DPCPP_INSTALLATION` enables installation of Intel® oneAPI DPC++/C++ Compiler.

The build process may take significant time and should finally create Docker image `dl_streamer:<tag>` (by default `latest`).
Validate Docker image with command:
```sh
docker images | grep dl_streamer
```
This command will return a line with image `dl_streamer:<tag>` description.
If the image is absent in your output, please repeat all the steps above.

### Step 4: Run Docker image
Some DL Streamer samples use display, first run the following command to allow connection from Docker container to X server on host:
```sh
xhost local:root
```

Then, run container:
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
-v ~/intel/dl_streamer/models:/root/intel/dl_streamer/models \
\
-v ~/intel/dl_streamer/video:/root/video-examples:ro \
-e VIDEO_EXAMPLES_DIR=/root/video-examples \
\
dl_streamer:<tag>
```
Here is the additional information and the meaning of some options in the docker run command:
* Option `--privileged` is required for Docker container to access the host system's GPU.
* Option `--net=host` provides host network access to container. It is needed for correct interaction with X server.
* Files `~/.Xauthority` and `/tmp/.X11-unix` mapped to the container are needed to ensure smooth authentication with X server.
* `-v` instances are needed to map host system directories inside Docker container.
* `-e` instances set Docker container environment variables. Samples need some of them set correctly to operate. Proxy variables are needed if host is behind firewall.
* Volume provided for `models` folder will be used to download and store the models. Environment variable MODELS_PATH in docker is responsible for it.
* Entrypoint of the docker is by default `/opt/intel/openvino/data_processing/dl_streamer/samples`.

Inside Docker image you can find DL Streamer samples at the entrypoint.<br>
Before using the samples, run the script `download_models.sh` (located in `samples` folder) to download the models required for samples.

> **NOTE**: if you want to use video from web camera as an input in sample `face_detection_and_classification.sh` you should mount the device with this command (add this command when running the container):
> ```sh
> -v /dev/video0:/dev/video0
> ```
> Now you can run the sample with video from web camera:
> ```sh
> ./face_detection_and_classification.sh /dev/video0
> ```

> **NOTE**: You can run Docker image using utility script located in `docker` folder:
> ```sh
> cd ~/intel/dlstreamer_gst/docker  # essential
> export DATA_PATH=~/intel/dl_streamer  # essential
> sudo ./run_docker_container.sh --video-examples-path=$DATA_PATH/video --models-path=$DATA_PATH/models --image-name=dl_streamer:<tag>
> ```

### Step 5: [Optional] Alder Lake support
See [Install on Alder Lake](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/Install-on-Alder-Lake) for 12th Gen Intel® Core™ processor (formerly Alder Lake) support.

# Next Steps

[DL Streamer Tutorial](DL%20Streamer%20Tutorial)

[Samples overview](../blob/master/samples/README.md)

```
* Other names and brands may be claimed as the property of others.
```
