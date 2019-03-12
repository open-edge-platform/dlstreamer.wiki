## Build dependencies
Currently we support building on Ubuntu 18.04. It allows you to get full GVA plugins experience on physical machine with Ubuntu 18.04. It uses default Gstreamer version from Ubuntu repos and iHD driver. These engage media acceleration for encode/decode operations.

   Instruction is [here](Build-dependencies-Ubuntu-18.04,-Gstreamer-pre-built,-software-and-hardware-decode)

## Build GVA plugins
After you went through one of above instructions and built dependencies, you must build GVA plugins:
* Clone this repo
   ```
   export GVA_HOME=$PWD
   git clone https://github.intel.com/video-analytics/gstreamer-plugins.git
   ```

* Build
   * Release:
      ```
      cd $GVA_HOME/gstreamer-plugins
      mkdir build
      cd build
      cmake ..
      make
      ```
      or just run script
      ```
      ./gstreamer-plugins/scripts/build.sh
      ```

* Set environment variables:

    ```shell
    source /opt/intel/computer_vision_sdk_2018.5.445/bin/setupvars.sh
    ```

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
## Run tests [OPTIONAL]

Run tests:
```shell
cd $GVA_HOME/gstreamer-plugins/build
make test
```
or
```shell
cd $GVA_HOME/gstreamer-plugins/build
ctest
```

## Run samples
Prepare video examples:
```
cd $GVA_HOME
git clone https://github.intel.com/video-analytics/video-examples.git
cd $GVA_HOME/gstreamer-plugins/samples/shell
```
Now you're able to [run samples](Build-and-Run#run-samples)
