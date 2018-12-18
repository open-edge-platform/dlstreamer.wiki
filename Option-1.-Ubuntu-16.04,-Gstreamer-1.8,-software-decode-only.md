# Build plugins
* Download and install OpenVINO R4
Register and download from https://software.seek.intel.com/openvino-toolkit. Make sure you're downloading R4 version. Now you got an archive with OpenVINO installer. Extract it and run:
```shell
sudo ./install_GUI.sh
```
Once you've done it and clicked "Next" button a few times you'll see prerequisites. Read it carefully, it can help you further. Click "Next", then choose to customize components. Exclude OpenVX and MediaSDK from installation, these components are not required for software decode scenario. Click "Next" and "Install", wait till setup is complete.

After installation you should get root folder /opt/intel/computer_vision_sdk (if you hadn't changed it during OpenVINO installation). Navigate to this folder and run:
```shell
cd install_dependencies
sudo ./install_cv_sdk_dependencies.sh
```