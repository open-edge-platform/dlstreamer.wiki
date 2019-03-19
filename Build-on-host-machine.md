## Build dependencies
Currently we support building on Ubuntu 18.04. It allows you to get full GVA plugins experience on physical machine with Ubuntu 18.04. It uses default Gstreamer version from Ubuntu repos and iHD driver. These engage media acceleration for encode/decode operations.

   For instruction how to build dependencies on Ubuntu 18.04 follow this [link](Build-dependencies-Ubuntu-18.04,-Gstreamer-pre-built,-software-and-hardware-decode)

## Build GVA plugins
After you went through one of above instructions and built dependencies, you must build GVA plugins:
* Clone this repo, if you haven't done this yet:
   ```
   cd ~
   git clone https://github.com/opencv/gst-video-analytics.git
   ```

* Set environment variables:

    ```shell
    source /opt/intel/computer_vision_sdk/bin/setupvars.sh
    ```

    * MODELS_DIR - path to intel models (usually it will be a folder inside OpenVINO installation path), e.g.:
    ```shell
    export MODELS_PATH=/opt/intel/computer_vision_sdk/deployment_tools/intel_models
    ```
    * GST_PLUGIN_PATH - path to GVA plugins, e.g.:
    ```shell
    export GST_PLUGIN_PATH=$GST_PLUGIN_PATH:~/gst-video-analytics/build/intel64/Release/lib
    ```
    * (optional) CK_TIMEOUT_MULTIPLIER - test timeout multiplier, e.g.:
    ```shell
    export CK_TIMEOUT_MULTIPLIER=20
    ```
    By default timeout is about 4 seconds.

* Build
   * Release:
      ```
      cd ~/gst-video-analytics
      mkdir build
      cd build
      cmake ..
      make -j8
      ```
      or just run script
      ```
      cd ~/gst-video-analytics/scripts/
      ./build.sh
      ```

## Acquire datasets, models and more
Before running samples, you should make sure you have video files, models, etc. which are needed:

1.  Create folders next to gst-video-analytics:
```sh
cd ~
mkdir intel_models
mkdir common_models
mkdir video-examples
mkdir datasets
```

> NOTE: These folders are used by script to start docker container as default paths where to look for mounted volumes

## Run samples
Now you're able to [run samples](Build-and-Run#run-samples)
