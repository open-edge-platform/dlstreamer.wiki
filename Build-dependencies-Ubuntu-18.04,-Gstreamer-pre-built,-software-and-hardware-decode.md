## Build GVA plugins dependencies
### Download and install OpenVINO R5

Register and download [OpenVINO R5-version toolkit for Linux](https://software.seek.intel.com/openvino-toolkit). Make sure you're downloading R5 version. Now you got an archive with OpenVINO installer. Extract it and run:
```shell
sudo ./install_GUI.sh
```
Once you've done it and clicked "Next" button a few times you'll see prerequisites. Read it carefully, it can help you further. Click "Next", then choose to customize components. Exclude OpenVX and MediaSDK from installation. Click "Next" and "Install", wait till setup is complete.

### Install OpenVINO dependencies

After installation you should get root folder /opt/intel/computer_vision_sdk (if you hadn't changed it during OpenVINO installation). Navigate to this folder and run:
```shell
cd install_dependencies
sudo ./install_cv_sdk_dependencies.sh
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
sudo ./install_NEO_OCL_driver.sh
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
* Download and unpack [MediaStack archive](https://github.com/Intel-Media-SDK/MediaSDK/releases/download/MediaSDK-2018-Q2.2/MediaStack.tar.gz).
Go to unpacked path and install MediaSDK:
```shell
sudo ./install_media.sh
```
* Install prerequisites:
```shell
sudo apt install autoconf libtool libdrm-dev xorg xorg-dev openbox libx11-dev libgl1-mesa-glx libgl1-mesa-dev
```
* Install Gstreamer from PPA:
```shell
sudo apt-get update && sudo apt-get install -y --no-install-recommends libgstreamer1.0-0 gstreamer1.0-plugins-base libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-plugins-good gstreamer1.0-plugins-ugly gstreamer1.0-tools libgstreamer-plugins-bad1.0-dev 
```
* Install Gstreamer VA-API:
```shell
sudo apt-get install libva-dev gstreamer1.0-vaapi
```

* Enable iHD driver for LibVA and GStreamer:
```shell
export LIBVA_DRIVER_NAME=iHD
export GST_VAAPI_ALL_DRIVERS=1
```

* Check VA-API:
Run vainfo and check that iHD driver is found and initialized successfully
```shell
vainfo
```
If iHD driver is not found then try to set path variable:
```shell
export LIBVA_DRIVERS_PATH=<path-to-iHD-driver-directory>
```

### Install Media Driver, GStreamer, GStramer VA-API from sources:
To use gstreamer vaapi plugins with Intel iHD driver:
* Uninstall libva:
```shell
apt-get remove libva*
```
* Install prerequisites:
```shell
apt install autoconf libtool libdrm-dev xorg xorg-dev openbox libx11-dev libgl1-mesa-glx libgl1-mesa-dev
```

* Build and install [media driver](https://github.com/intel/media-driver) and its dependencies manually...
  * Clone, build and install [GmmLib](https://github.com/intel/gmmlib.git) (git tag _intel-gmmlib-18.4.1_)
  * Clone, build and install [LibVA](https://github.com/intel/libva.git) (git commit _382acf177ce18c069e0293408afa34c5875296ff_)
  * Clone, build and install [LibVA Tools](https://github.com/intel/libva-utils.git) (git tag 2.3.0)
  * Clone, build and install [media-driver](https://github.com/intel/media-driver) (git tag _intel-media-18.4.pre5_)

...or just run this script:
```shell
./{path_to_gstreamer-plugins}/scripts/build_install_libva_u18.sh
```

* Enable iHD driver for LibVA and GStreamer:
```shell
export LIBVA_DRIVER_NAME=iHD
export GST_VAAPI_ALL_DRIVERS=1
```

* Check VAAPI

Run vainfo and check that iHD driver is found and initialized successfully
```shell
vainfo
```
If iHD driver is not found then try to set path variable:
```shell
export LIBVA_DRIVERS_PATH=<path-to-iHD-driver-directory>
```

* Install GStreamer from sources:
```shell
apt-get install libpciaccess-dev libxml2-dev yasm wget libudev-dev gobject-introspection libgirepository1.0-dev libjpeg-dev
git clone https://github.intel.com/video-analytics/gstreamer-from-source
./gstreamer-from-source/build_install_gstreamer.sh /usr/local
./gstreamer-from-source/build_install_gstreamer_vaapi.sh /usr/local
```

## Build GVA plugins
Now you're able to continue and [build GVA plugins](Build-on-host-machine#build-gva-plugins)