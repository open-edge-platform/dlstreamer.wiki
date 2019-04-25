## Build dependencies
Currently we support building on Ubuntu 18.04. It allows you to get full GVA plugins experience on physical machine with Ubuntu 18.04. It uses default Gstreamer version from Ubuntu repos and iHD driver. These engage media acceleration for encode/decode operations.

   For instruction how to build dependencies on Ubuntu 18.04 follow this [link](Build-dependencies-Ubuntu-18.04,-Gstreamer-pre-built,-software-and-hardware-decode)

## Build GVA plugins
After you went through one of above instructions and built dependencies, you must build GVA plugins:
* Clone this repo, if you haven't done this yet:
   ```
   cd ~
   git clone https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins.git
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
    export GST_PLUGIN_PATH=$GST_PLUGIN_PATH:~/gstreamer-plugins/build/intel64/Release/lib
    ```
    * (optional) CK_TIMEOUT_MULTIPLIER - test timeout multiplier, e.g.:
    ```shell
    export CK_TIMEOUT_MULTIPLIER=20
    ```
    By default timeout is about 4 seconds.

* Build
   * Release:
      ```
      cd ~/gstreamer-plugins
      mkdir build
      cd build
      cmake ..
      make -j8
      ```
      or just run script
      ```
      cd ~/gstreamer-plugins/scripts/
      ./build.sh
      ```

## Run tests [OPTIONAL]

Run tests:
```shell
cd ~/gstreamer-plugins/scripts/
./run_tests.sh ../build/ false ./ctest_results/
```
or
```shell
cd ~/gstreamer-plugins/build
ctest
```

## Acquire datasets, models and more
Before running samples, you should make sure you have video files, models, etc. which are needed:

1.  Create folders next to gstreamer-plugins:
```sh
cd ~
mkdir intel_models
mkdir common_models
mkdir video-examples
mkdir datasets
```

2. Get models:
 * Use model_downloader from installed openvino package. More information about model_downloader [here](https://github.com/opencv/open_model_zoo).
   ```sh
   # Navigate to model_downloader.py
   cd /opt/intel/openvino/deployment_tools/tools/model_downloader/
   
   # common template for downloading FP32 model below
   # python3 downloader.py --name <model-name> -o ~/open_model_zoo/intel_models/<model-name>/FP32
   
   # run python3 downloader.py --print_all to see available models. Run command below to download
   python3 downloader.py -c ~/gstreamer-plugins/samples/model_downloader_configs/gst_samples_intel_models.yml --all -o ~/gstva/models/intel
   python3 downloader.py -c ~/gstreamer-plugins/samples/model_downloader_configs/gst_samples_raw_models.yml --all -o ~/gstva/raw_models
   ```
   Intel models can be used without convertation.
   
   For download other models use:
   ```sh
   python3 downloader.py --name <model-name> -o <output_models_dir>
   ```
 * Convert arbitrary model to IR format with model-optimizer from installed openvino package. More information about model_optimizer [here](https://software.intel.com/en-us/articles/OpenVINO-ModelOptimizer).
   ```sh
   # Navigate to model_optimizer
   cd /opt/intel/openvino/deployment_tools/model_optimizer/
   ```
   Setup environment using [Installation instructions](https://github.com/opencv/dldt/blob/2018/model-optimizer/README.md).

   Convert ssd300 model:
   ```sh
   # Move files
   mv ~/gstva/raw_models/ssd300/models/VGGNet/VOC0712Plus/SSD_300x300_ft/deploy.prototxt ~/gstva/raw_models/ssd300/deploy.prototxt
   mv ~/gstva/raw_models/ssd300/models/VGGNet/VOC0712Plus/SSD_300x300_ft/VGG_VOC0712Plus_SSD_300x300_ft_iter_160000.caffemodel ~/gstva/raw_models/ssd300/ssd300.caffemodel
   # Optimize model
   python mo.py --framework caffe --input_model  ~/gstva/raw_models/ssd300/ssd300.caffemodel --input_proto ~/gstva/raw_models/ssd300/deploy.prototxt --data_type FP32 --mean_values data[104.0,117.0,123.0] --output_dir ~/gstva/models/common/ssd300-fp32/
   ```
   Convert mobilenet-ssd model:
   ```sh
   # Optimize model
   python mo.py --framework caffe --input_model  ~/gstva/raw_models/mobilenet-ssd/mobilenet-ssd.caffemodel --input_proto ~/gstva/raw_models/mobilenet-ssd/mobilenet-ssd.prototxt --data_type FP32 --mean_values data[127.5,127.5,127.5] --scale_values data[127.50223128904757] --output_dir ~/gstva/models/common/mobilenet-ssd-fp32/
   ```
    Get and convert yolov3 model. More detailed instructions [here](https://docs.openvinotoolkit.org/2019_R1/_docs_MO_DG_prepare_model_convert_model_tf_specific_Convert_YOLO_From_Tensorflow.html).
    
    Use model optimizer virtualenv.
    ```sh
    cd ~/gstva/raw_models
    git clone https://github.com/mystic123/tensorflow-yolo-v3.git
    cd tensorflow-yolo-v3
    git checkout ed60b90
    # Download coco labels 
    wget https://raw.githubusercontent.com/pjreddie/darknet/master/data/coco.names
    # Download weights
    wget https://pjreddie.com/media/files/yolov3.weights

    # Run convert
    python convert_weights_pb.py --class_names coco.names --data_format NHWC --weights_file yolov3.weights --size 416
    ```
    To generate the IR of the YOLOv3 TensorFlow model, run:
    ```sh
    # Optimize model
    python mo.py --framework tf --input_model ~/gstva/raw_models/tensorflow-yolo-v3/frozen_darknet_yolov3_model.pb --tensorflow_use_custom_operations_config ~/gstreamer-plugins/samples/model_optimizer_configs/yolo_v3.json --input_shape [1,416,416,3] --data_type=FP32 -o ~/gstva/models/common/yolov3-fp32
    ```

    If there is a problem like this:
    ```
    ...
    ...
    ...
    [ ERROR ]  List of operations that cannot be converted to IE IR:
    [ ERROR ]      LeakyRelu (72)
    [ ERROR ]          detector/darknet-53/Conv/LeakyRelu
    ...
    ...
    ...
    ```
    Install the following version of tensorflow:
    ```
    pip install tensorflow==1.12.0 --upgrade
    ```

3. Now, the most programmer step. We will use `git` to copy our video examples, but like a true-programmers we won't use `git-lfs`:

```sh
git clone https://gitlab.devtools.intel.com/video-analytics/video-examples.git video-examples
```

## Run samples
Now you're able to [run samples](Build-and-Run#run-samples)
