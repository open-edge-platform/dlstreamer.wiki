## Prerequisites on host system
Your system should have installed docker client in order to pull docker images.  
Docker images are hosted on secured Harbor* docker repository https://nnlsdpdocker-repo.inn.intel.com which is visible to Intel Internal network. Server have secured certificate valid in the Intel network. 

## Pulling image from registry
```sh
docker login nnlsdpdocker-repo.inn.intel.com
docker pull nnlsdpdocker-repo.inn.intel.com/va/gstreamer-plugins:latest
docker tag nnlsdpdocker-repo.inn.intel.com/va/gstreamer-plugins:latest gstreamer-plugins:latest
```
> Login to the registry can be performed using your IDSID and password.

If you observe following error:

```
Error response from daemon: Get https://nnlsdpdocker-repo.inn.intel.com/v2/: x509: certificate signed by unknown authority
```
Follow steps described on [SDP Docker Registry](Secure-docker-registry) to fix issue
 
> If https://nnlsdpdocker-repo.inn.intel.com host is unreachable from  your network, you need to build docker image manually from this repo sources. For that please use another way to acquire docker image - [build it from this repo sources](Build-docker-image-from-sources-and-run-docker-container)


## Acquire datasets, models and more
Now, after you acquired `gstreamer-plugins` image, you are ready to run container. But before doing such, you should do some pre-actions to be able to mount video files, models, etc. to container:

1.  Create temporary folder somewhere you would like to work (e.g. `~`) and few more for models and datasets

    ```sh
    mkdir ~/gstva
    mkdir ~/gstva/models
    mkdir ~/gstva/models/intel
    mkdir ~/gstva/models/common
    mkdir ~/gstva/video
    mkdir ~/gstva/datasets
    ```

2. Get models
 * Get [OpenModelZoo repo](https://github.com/opencv/open_model_zoo) and download models that you want with python script:
   ```sh
   git clone https://github.com/opencv/open_model_zoo.git ~/open_model_zoo
   cd ~/open_model_zoo/model_downloader
   
   # common template for downloading FP32 model below
   # python3 downloader.py --name <model-name> -o ~/open_model_zoo/intel_models/<model-name>/FP32
   
   # run python3 downloader.py --print_all to see available models. Run command below to download
   python3 downloader.py --list ~/gstreamer-plugins/samples/model_downloader_configs/intel_models.LST -o ~/gstva/models/intel
   python3 downloader.py --list ~/gstreamer-plugins/samples/model_downloader_configs/raw_models.LST -o ~/gstva/raw_models
   ```
   Intel models can be used without conversion.
   
   To download additional models use:
   ```sh
   python3 downloader.py --name <model-name> -o <output_models_dir>
   ```
 * Convert arbitrary model to IR format with [Model Optimizer](https://software.intel.com/en-us/articles/OpenVINO-ModelOptimizer).
   Use model-optimizer from https://github.com/opencv/dldt.
   ```sh
   # Clone repository
   git clone https://github.com/opencv/dldt.git ~/dldt
   cd ~/dldt/model-optimizer
   ```
   **Setup environment** using [Installation instructions](https://github.com/opencv/dldt/blob/2018/model-optimizer/README.md).
    Install the following version of tensorflow:
    ```
    pip install tensorflow==1.12.0 --upgrade
    ```

   Convert ssd300 model:
   ```sh
   # Move files
   mkdir ~/gstva/raw_models/ssd300
   mv ~/gstva/raw_models/object_detection/common/ssd/300/caffe/models/VGGNet/VOC0712Plus/SSD_300x300_ft/deploy.prototxt ~/gstva/raw_models/ssd300/deploy.prototxt
   mv ~/gstva/raw_models/object_detection/common/ssd/300/caffe/models/VGGNet/VOC0712Plus/SSD_300x300_ft/VGG_VOC0712Plus_SSD_300x300_ft_iter_160000.caffemodel ~/gstva/raw_models/ssd300/ssd300.caffemodel

   # Optimize model
   python3 mo.py --framework caffe --input_model  ~/gstva/raw_models/ssd300/ssd300.caffemodel --input_proto ~/gstva/raw_models/ssd300/deploy.prototxt --data_type FP32 --mean_values data[104.0,117.0,123.0] --output_dir ~/gstva/models/common/ssd300-fp32/
   ```
   Convert mobilenet-ssd model:
   ```sh
   # Optimize model
   python3 mo.py --framework caffe --input_model  ~/gstva/raw_models/object_detection/common/mobilenet-ssd/caffe/mobilenet-ssd.caffemodel --input_proto ~/gstva/raw_models/object_detection/common/mobilenet-ssd/caffe/mobilenet-ssd.prototxt --data_type FP32 --mean_values data[127.5,127.5,127.5] --scale_values data[127.50223128904757] --output_dir ~/gstva/models/common/mobilenet-ssd-fp32/
   ```
    Getting and convert yolov3 model. More detailed instructions [here](https://docs.openvinotoolkit.org/2019_R1/_docs_MO_DG_prepare_model_convert_model_tf_specific_Convert_YOLO_From_Tensorflow.html).
    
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
    python3 convert_weights_pb.py --class_names coco.names --data_format NHWC --weights_file yolov3.weights --size 416
    ```
    To generate the IR of the YOLOv3 TensorFlow model, run:
    ```sh
    cd ~/dldt/model-optimizer
    # Optimize model
    python3 mo.py --framework tf --input_model ~/gstva/raw_models/tensorflow-yolo-v3/frozen_darknet_yolov3_model.pb --tensorflow_use_custom_operations_config ~/gstreamer-plugins/samples/model_optimizer_configs/yolo_v3.json --input_shape [1,416,416,3] --data_type=FP32 -o ~/gstva/models/common/yolov3-fp32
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

3. OK, if you are here, you definitely would like to check out this release, but it is the most difficult part of this how-to: we are going to copy OpenCV datasets into the `gstva/datasets`, but to avoid misleading let's call them `images` and put them under this name

   ```sh
   rsync -r /nfs/site/proj/sfp/sfp_automotive/va/datasets/ ~/gstva/datasets/images
   ```

4. Now, the most programmer step. We will use `git` to copy our video examples, but like a true-programmers we won't use `git-lfs`:

   ```sh
   git clone https://gitlab.devtools.intel.com/video-analytics/video-examples.git ~/gstva/video
   ```

## Run docker container
Now you're all set and ready to run container. You can do it two ways:
 * [With plain `docker run` command](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/wikis/Docker-Run)
 * [With user-friendly shell script that hides details of `docker run`](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/wikis/Docker-Run-Script)
