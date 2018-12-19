## Build dependencies
Below you can find a set of possible ways to build plugins and run samples on host machine in following format: _OS, Gstreamer version, software/hardware support_. Choose one of these:

1. Ubuntu 16.04, Gstreamer pre-built, software decode only

   This option is one of the easiest and recommended ways to try GVA plugins on physical machine. It uses default Gstreamer version from Ubuntu repos and doesn't enable media acceleration for encode/decode operations (no gstreamer-vaapi and MediaSDK installation). Although inference can be done on GPU.
   
   Instruction is [here](Build-dependencies-Ubuntu-16.04,-Gstreamer-pre-built,-software-decode-only)

2. Ubuntu 16.04, Gstreamer latest, software & hardware decode

   This option allows you to get full GVA plugins experience on physical machine. It uses the latest Gstreamer version built from sources and iHD driver. These engage media acceleration for encode/decode operations.

   Instruction is [here](Build-dependencies-Ubuntu-16.04,-Gstreamer-latest,-software-&-hardware-decode)

3. Ubuntu 18.04, Gstreamer pre-built, software & hardware decode

   This option allows you to get full GVA plugins experience on physical machine with Ubuntu 18.04. It uses default Gstreamer version from Ubuntu repos (which is higher than the one for Ubuntu 16.04) and iHD driver. These engage media acceleration for encode/decode operations.

   Instruction is [here](Build-dependencies-Ubuntu-18.04,-Gstreamer-pre-built,-software-&-hardware-decode)

## Build GVA plugins
After you went through one of above instructions and built dependencies, you must build GVA plugins:
* Clone this repo
   ```
   export GVA_HOME=$PWD
   git clone https://github.intel.com/video-analytics/gstreamer-plugins.git
   ```

* Build
   * Debug:
      ```
      cd $GVA_HOME/gstreamer-plugins
      mkdir build
      cd build
      cmake -DCMAKE_BUILD_TYPE=Debug ..
      make
      ```
   * Release:
      ```
      cd $GVA_HOME/gstreamer-plugins
      mkdir build
      cd build
      cmake ..
      make
      ```
## Run samples
Full list of samples with descriptions can be found [here](https://github.intel.com/video-analytics/gstreamer-plugins/blob/master/samples/shell/Readme.md). This instruction is quite extensive, so if you just want a  quick and easy dive-in, you do following:
* Get video files for samples (put it near gstreamer-plugins folder)
   ```
   cd $GVA_HOME
   git clone https://github.intel.com/video-analytics/video-examples.git
   ```

* Run samples
   ```
   cd $GVA_HOME/gstreamer-plugins/samples/shell
   ./face_attributes.sh
   ```
* Now you should see playing a video with object detection (boxes around faces are drawn on video frames)

Learn from samples sources how GVA plugins should be used.

## Run tests
How to run (from build directory):
1. Set env variables:
    * MODELS_DIR - path to intel models (usually it will be a folder inside OpenVINO installation path), e.g.:
       ```shell
       export MODELS_DIR=/opt/intel/computer_vision_sdk/deployment_tools/intel_models
       ```
    * GST_PLUGIN_PATH - path to GVA plugins, e.g.:
       ```shell
       export GST_PLUGIN_PATH=$GST_PLUGIN_PATH:$GVA_HOME/gstreamer-plugins/build/intel64/Release/lib
       ```
    * (optional) CK_TIMEOUT_MULTIPLIER - test timeout multiplier, e.g.:
       ```shell
       export CK_TIMEOUT_MULTIPLIER=20
       ```
       By default timeout is about 4 seconds.
2. Run tests:
    ```shell
    cd $GVA_HOME/gstreamer-plugins/build
    make test
    ```
    or
    ```shell
    cd $GVA_HOME/gstreamer-plugins/build
    ctest
    ```
