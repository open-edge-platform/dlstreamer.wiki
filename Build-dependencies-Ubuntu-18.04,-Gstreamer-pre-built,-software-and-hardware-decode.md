## Build GVA plugins dependencies
First, install some of the basic packages that may be already pre-installed on your Ubuntu distribution:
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
       ocl-icd-libopencl1
```
Some components need to be built from source to target specific versions of the dependencies. Paho MQTT version is 1.3.0. RDKafka is 1.0.0-RC7
```sh
export PAHO_VER=1.3.0
export PAHO_REPO=https://github.com/eclipse/paho.mqtt.c/archive/v${PAHO_VER}.tar.gz
wget -O - ${PAHO_REPO} | tar -xz; \
      cd paho.mqtt.c-${PAHO_VER};  \
      make;  \
      make install;

export RDKAFKA_VER=1.0.0-RC7
export RDKAFKA_REPO=https://github.com/edenhill/librdkafka/archive/v${RDKAFKA_VER}.tar.gz
wget -O - ${RDKAFKA_REPO} | tar -xz; \
      cd librdkafka-${RDKAFKA_VER}; \
      ./configure; \
      make;  \
      make install;
```

### Download and install OpenVINO R5

Register and download [OpenVINO R5-version toolkit for Linux](https://software.seek.intel.com/openvino-toolkit). Make sure you're downloading R5 version. Now you got an archive with OpenVINO installer. Extract it and run:
```shell
sudo ./install_GUI.sh
```
Once you've done it and clicked "Next" button a few times you'll see prerequisites. Read it carefully, it can help you further. Click "Next", then choose to customize components. Exclude OpenVX and MediaSDK from installation. Click "Next" and "Install", wait till setup is complete.

### Install OpenVINO dependencies

After installation you should get root folder /opt/intel/computer_vision_sdk (if you hadn't changed it during OpenVINO installation). Navigate to this folder and run:
```shell
cd /opt/intel/computer_vision_sdk/install_dependencies
sudo -E ./install_cv_sdk_dependencies.sh
```

### Install OpenCL
Check if OpenCL drivers are installed:
```shell
sudo apt-get install clinfo
clinfo
```
Output should be like: "Number of platforms: 0". If it's not 0, you have OpenCL driver already. You can either skip this step or reinstall it as described below, it's up to you. To install it, run:
```shell
cd /opt/intel/computer_vision_sdk/install_dependencies
sudo -E ./install_NEO_OCL_driver.sh
```
If it ends with an error while installing debian packages (you'll see it in terminal output), manually remove them (sudo dpkg -P <package_name>), and then fix install_NEO_OCL_driver.sh, so that it will install not all packages (*.deb), but only one deb package - something like intel-opencl_18.28.11080_amd64.deb. Try to run it once more and check if it have ended successfully.
Reboot machine.

Now, run:
```
clinfo
```
This time it must have a solid output. If it's not - something went wrong and you've got to find another way to install OpenCL

### Setup OpenVINO environment variables into current shell:
```shell
source /opt/intel/computer_vision_sdk/bin/setupvars.sh
```

### Install Media Driver, GStreamer, GStramer VA-API from PPA
* Install dependencies:  
   To install these dependencies you should use script [install_dependencies.sh](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/blob/master/scripts/install_dependencies.sh):
   ```shell
   cd ~
   git clone https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins.git
   cd ~/gstreamer-plugins/scripts
   ./install_dependencies.sh
   ```

* Check VA-API:  
   Run vainfo and check that iHD driver is found and initialized successfully
   ```shell
   sudo apt-get install vainfo
   vainfo
   ```
   It's OK, if iHD driver is not found. Source [setup_env.sh](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/blob/master/scripts/setup_env.sh) script:
   ```shell
   cd ~/gstreamer-plugins/scripts
   source ./setup_env.sh
   ```
   Now `vainfo` should have clear output

## Build GVA plugins
Now you're able to continue and [build GVA plugins](Build-on-host-machine#build-gva-plugins)