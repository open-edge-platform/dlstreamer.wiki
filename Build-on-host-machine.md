## Build dependencies
Currently we support building on Ubuntu 18.04. It allows you to get full GVA plugins experience on physical machine with Ubuntu 18.04. It uses default Gstreamer version from Ubuntu repos and iHD driver. These engage media acceleration for encode/decode operations.

   For instruction how to build dependencies on Ubuntu 18.04 follow this [link](Build-dependencies-Ubuntu-18.04,-Gstreamer-pre-built,-software-and-hardware-decode)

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
    export MODELS_PATH=/opt/intel/computer_vision_sdk/deployment_tools/intel_models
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
cd $GVA_HOME/gstreamer-plugins/scripts/
./run_tests.sh ../build/ false ./ctest_results/
```
or
```shell
cd $GVA_HOME/gstreamer-plugins/build
ctest
```

## Acquire datasets, models and more
Before running samples, you should make sure you have video files, models, etc. which are needed:

1.  Create folders next to gstreamer-plugins:
```sh
cd gstreamer-plugins/..
mkdir intel_models
mkdir common_models
mkdir video-examples
mkdir datasets
```

2. Copy from the share OpenVINO models (I like to call them `intel_models`, let's keep doing this through this how-to)
>  slash at the end of path is required
```sh
rsync -r /nfs/site/proj/sfp/sfp_automotive/va/models/openVINO/2018.5.445/ intel_models
```

3. Copy from the share **NON**-`intel_models` (This one I like to call `common_models`, you know what we are going to do with this naming :wink:)

```sh
rsync -r /nfs/site/proj/sfp/sfp_automotive/common/models/ common_models
```

4. Now, the most programmer step. We will use `git` to copy our video examples, but like a true-programmers we won't use `git-lfs`:

```sh
git clone https://gitlab.devtools.intel.com/video-analytics/video-examples.git video-examples
```

## Run samples
Now you're able to [run samples](Build-and-Run#run-samples)
