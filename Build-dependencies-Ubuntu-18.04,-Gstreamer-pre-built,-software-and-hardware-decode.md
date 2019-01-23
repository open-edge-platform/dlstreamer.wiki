## Build GVA plugins dependencies
### Download and install OpenVINO R5

Register and download from https://software.seek.intel.com/openvino-toolkit. Make sure you're downloading R5 version. Now you got an archive with OpenVINO installer. Extract it and run:
```shell
sudo ./install_GUI.sh
```
Once you've done it and clicked "Next" button a few times you'll see prerequisites. Read it carefully, it can help you further. Click "Next", then choose to customize components. Exclude OpenVX from installation, this component is not required for software decode scenario. Click "Next" and "Install", wait till setup is complete.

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

### Install MediaSDK
* Download `MediaStack.tar.gz` archive from [MediaStack][media_stack_link]
* Install
   ```shell
   export MSDK=/opt/intel/mediasdk/lib64
   tar xf MediaStack.tar.gz
   cd MediaStack && sudo ./install_media.sh && cd .. && rm -rf MediaStack
   # Prepare MediaSDK env for VAAPI. Workaround for MSDK installation bugs.
   sudo ln -s ${MSDK}/libva.so.2.100.0 ${MSDK}/libva.so && sudo ln -s ${MSDK}/libva-x11.so.2.100.0 ${MSDK}/libva-x11.so && sudo ln -s ${MSDK}/libva-drm.so.2.100.0 ${MSDK}/libva-drm.so && sudo sed -i 's/\/usr\/lib64/\/opt\/intel\/mediasdk\/lib64/g' ${MSDK}/libva.la ${MSDK}/libva-drm.la ${MSDK}/libva-x11.la
   ```
* Reboot

### Setup OpenVINO environment variables into current shell:
```shell
source /opt/intel/computer_vision_sdk/bin/setupvars.sh
```

### Install GStreamer:
```shell
sudo apt-get install libgstreamer1.0* gstreamer1.0-plugins-* libgstreamer-plugins-* gstreamer1.0-tools gstreamer1.0-libav gstreamer1.0-vaapi
```

### VAAPI with iHD

gstreamer-vaapi works on Ubuntu 18.04 with iHD graphics driver out of the box. All you need to do is to set env variables

```shell
export LIBVA_DRIVER_NAME=iHD
export GST_VAAPI_ALL_DRIVERS=1
```


## 6. Build GVA plugins
Now you're able to continue and [build GVA plugins](Build-on-host-machine#build-gva-plugins)