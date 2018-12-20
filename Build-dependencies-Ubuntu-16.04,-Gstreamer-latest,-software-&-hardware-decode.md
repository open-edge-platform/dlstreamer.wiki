## Build GVA plugins dependencies
* Download and install OpenVINO R4

   Register and download from https://software.seek.intel.com/openvino-toolkit. Make sure you're downloading R4 version. Now you got an archive with OpenVINO installer. Extract it and run:
   ```shell
   sudo ./install_GUI.sh
   ```
   Once you've done it and clicked "Next" button a few times you'll see prerequisites. Read it carefully, it can help you further. Click "Next", then choose to customize components. Exclude OpenVX from installation, this component is not required for software decode scenario. Click "Next" and "Install", wait till setup is complete.

* Install OpenVINO dependencies

   After installation you should get root folder /opt/intel/computer_vision_sdk (if you hadn't changed it during OpenVINO installation). Navigate to this folder and run:
   ```shell
   cd install_dependencies
   sudo ./install_cv_sdk_dependencies.sh
   ```

* Install OpenCL

   TODO

* Install MediaSDK

   TODO

* Setup OpenVINO environment variables into current shell:
   ```shell
   source /opt/intel/computer_vision_sdk/bin/setupvars.sh
   ```

* Install GStreamer from sources:
   ```shell
   git clone https://github.intel.com/video-analytics/gstreamer-from-source
   ./gstreamer-from-source/build_install_gstreamer.sh
   ```

## Build GVA plugins
Now you're able to continue and [build GVA plugins](Build-on-host-machine#build-gva-plugins)