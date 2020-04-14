This tutorial demonstrates advanced usages for Gstreamer Video Analytics (GVA) Plugins. After completing the exercises in the tutorial you should be able to:

- Publish inference results to file
- Convert a deep learning model to Intermediate Representation format

**Prerequisites**:

- [Install Guide](Install-Guide)
- [Gstreamer Video Analytics Tutorial](GStreamer%20Video%20Analytics%20Tutorial)
  
# Publish Inference Results

This section demonstrates the use of [`gvametaconvert`](https://github.com/opencv/gst-video-analytics/wiki/gvametaconvert) along with [`gvametapublish`](https://github.com/opencv/gst-video-analytics/wiki/gvametapublish) to save inference results. We will extent the pipeline from [Exercise 2](GStreamer%20Video%20Analytics%20Tutorial#classification-pipeline) for publishing detection and classification results to a `JSON` file from a Gstreamer Pipeline using GVA elements `gvadetect`, `gvametaconvert`, `gvametapublish`.

**NOTE**:</br>
The same video from [Exercise 1](GStreamer%20Video%20Analytics%20Tutorial#simple-pipeline) can be used for this exercise. This exercise will be using IR files downloaded from OMZ in [Exercise 1](GStreamer%20Video%20Analytics%20Tutorial#simple-pipeline).

Before a pipeline can be created, make sure the environments are set:

```sh
source /opt/intel/openvino/bin/setupvars.sh
source ~/gva/gst-video-analytics/scripts/setup_env.sh
```

Export the model and model_proc files for easy navigation:

```sh
export DETECTION_MODEL=~/intel/dl_streamer/models/intel/person-vehicle-bike-detection-crossroad-0078/FP32/person-vehicle-bike-detection-crossroad-0078.xml
export DETECTION_MODEL_PROC=~/gva/gst-video-analytics/samples/gst-launch/vehicle_pedestrian_tracking/model_proc/person-vehicle-bike-detection-crossroad-0078.json
export VEHICLE_CLASSIFICATION_MODEL=~/intel/dl_streamer/models/intel/vehicle-attributes-recognition-barrier-0039/FP32/vehicle-attributes-recognition-barrier-0039.xml
export VEHICLE_CLASSIFICATION_MODEL_PROC=~/gva/gst-video-analytics/samples/gst-launch/vehicle_pedestrian_tracking/model_proc/vehicle-attributes-recognition-barrier-0039.json
```

Export the video file path:

```sh
# replace <path/to/video> with video file
export VIDEO_EXAMPLE=<path/to/video>
```

```sh
# replace <path/to/output/file> with output file 
export OUTFILE=<path/to/output/file>
```

Create and run the pipeline:

```sh
gst-launch-1.0 \
    filesrc location=${VIDEO_EXAMPLE} ! decodebin ! video/x-raw ! videoconvert ! \
    gvadetect model=${DETECTION_MODEL} model_proc=${DETECTION_MODEL_PROC} device=CPU ! queue ! \
    gvaclassify model=${VEHICLE_CLASSIFICATION_MODEL} model-proc=${VEHICLE_CLASSIFICATION_MODEL_PROC} device=CPU object-class=vehicle ! queue ! \
    gvametaconvert converter=json method=all ! \
    gvametapublish method=file filepath=${OUTFILE} outputformat=stream  ! \
    fakesink
```

`gvametaconvert` uses optional parameters `converter=json` to convert inferenced data to `GstGVAJSONMeta`, a custom data structure that represents `JSON` metadata. `gvametapublish` uses optional parameters `method=file` to publish inference results to a file, and `filepath=${OUTFILE}`, to designate the file that stores the inference results. </br>

The above pipeline takes the output `GstGVAJSONMeta` from `gvametaconvert` and saves it into a newly created file represented by `${OUTFILE}`. Visit GVA elements [`gvametaconvert`](gvametaconvert) and [`gvametapublish`](gvametapublish) documentations for more information about those gva elements and their optional parameters.

Run the pipeline and wait for the pipeline to finish running, indicated by the terminal messagges. After the pipeline finishes running, a `JSON` file with inference results is created. The script above can be found in the [`metapublish`](https://github.com/opencv/gst-video-analytics/blob/master/samples/shell/metapublish/vehicle_detection_publish_file.shfolder) folder of GVA plugins sample scripts. The same folder also shows how to publish results to Kafka* and MQTT*.

# Convert Convolutional Neural Network (CNN) Models to Intermediate Representation (IR) for GVA Pipelines <a name="convert-CNN"></a>

The GVA elements require models in IR format for inference, and probably you have CNN models that need to be converted to IR format to use the GVA elements. This section demonstrates how to use the Model Optimizer -- part of OpenVINO<sup>&#8482;</sup> Toolkit, to convert CNN models to IR format.

The examples in this section include extra steps to download the original model from public site and convert it to IR format for usage by the GVA plugin. This shows how to use GVA plugin in real scenario.

- Git clone [Model Optimizer](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_Deep_Learning_Model_Optimizer_DevGuide.html):

```sh
git clone https://github.com/opencv/dldt.git ~/gva/dldt  # contains folder model-optimizer
```

- Setup environment using [Installation instructions](https://github.com/opencv/dldt/blob/2019/model-optimizer/README)

- Install Tensorflow* v<b>1.12.0</b>:

```sh
pip install tensorflow==1.12.0 --upgrade
```

## Convert Caffe* models <a name="convert-caffe-models"></a>

### Example 1. Convert ssd300 model

```sh
mkdir -p ~/gva/data/models/non_ir/ssd300  # to hold downloads
cd ~/gva/open_model_zoo/tools/downloader  # was cloned on step 2.2 of current instruction
python3 downloader.py --name ssd300 -o ~/gva/data/models/non_ir/ssd300  # download ssd300

# convert model
cd ~/gva/dldt/model-optimizer  # was cloned on step 5.1 of current instruction
python3 mo.py --framework caffe --input_model ~/gva/data/models/non_ir/ssd300/object_detection/common/ssd/300/caffe/models/VGGNet/VOC0712Plus/SSD_300x300_ft/VGG_VOC0712Plus_SSD_300x300_ft_iter_160000.caffemodel --input_proto ~/gva/data/models/non_ir/ssd300/object_detection/common/ssd/300/caffe/models/VGGNet/VOC0712Plus/SSD_300x300_ft/deploy.prototxt --data_type FP32 --mean_values data[104.0,117.0,123.0] --output_dir ~/gva/data/models/common/ssd300-fp32/

# give handy names
mv ~/gva/data/models/common/ssd300-fp32/VGG_VOC0712Plus_SSD_300x300_ft_iter_160000.xml ~/gva/data/models/common/ssd300-fp32/ssd300.xml
mv ~/gva/data/models/common/ssd300-fp32/VGG_VOC0712Plus_SSD_300x300_ft_iter_160000.bin ~/gva/data/models/common/ssd300-fp32/ssd300.bin

rm -rf ~/gva/data/models/non_ir/ssd300  # delete ssd300 in Caffe format

# done
```

### Example 2. Convert mobilenet-ssd model

```sh
mkdir -p ~/gva/data/models/non_ir/mobilenet-ssd  # to hold downloads
cd ~/gva/open_model_zoo/tools/downloader  # was cloned on step 2.2 of current instruction
python3 downloader.py --name mobilenet-ssd -o ~/gva/data/models/non_ir/mobilenet-ssd  # download mobilenet-ssd

# convert model
cd ~/gva/dldt/model-optimizer  # was cloned on step 5.1 of current instruction
python3 mo.py --framework caffe --input_model ~/gva/data/models/non_ir/mobilenet-ssd/object_detection/common/mobilenet-ssd/caffe/mobilenet-ssd.caffemodel --input_proto ~/gva/data/models/non_ir/mobilenet-ssd/object_detection/common/mobilenet-ssd/caffe/mobilenet-ssd.prototxt --data_type FP32 --mean_values data[127.5,127.5,127.5] --scale_values data[127.50223128904757] --output_dir ~/gva/data/models/common/mobilenet-ssd-fp32/

rm -rf ~/gva/data/models/non_ir/mobilenet-ssd  # delete mobilenet-ssd in Caffe format

# done
```

## Convert TensorFlow* models <a name="use-tensorflow-models"></a>

### Example 1. Convert Yolov3 model

You can find more detailed instructions [here](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_prepare_model_convert_model_tf_specific_Convert_YOLO_From_Tensorflow.html), but here is the quick way:

```sh
git clone https://github.com/mystic123/tensorflow-yolo-v3.git ~/gva/data/models/non_ir/yolov3  # download yolov3
cd ~/gva/data/models/non_ir/yolov3
git checkout ed60b90  # choose particular commit
wget https://raw.githubusercontent.com/pjreddie/darknet/master/data/coco.names  # download coco labels
wget https://pjreddie.com/media/files/yolov3.weights  # download weights

# convert weights
python3 convert_weights_pb.py --class_names coco.names --data_format NHWC --weights_file yolov3.weights --size 416

# convert model
cd ~/gva/dldt/model-optimizer  # was cloned on step 5 of current instruction
python3 mo.py --framework tf --input_model ~/gva/data/models/non_ir/yolov3/frozen_darknet_yolov3_model.pb --tensorflow_use_custom_operations_config ~/gva/gst-video-analytics/samples/model_optimizer_configs/yolo_v3.json --input_shape [1,416,416,3] --data_type=FP32 -o ~/gva/data/models/common/yolov3-fp32

rm -rf ~/gva/data/models/non_ir/yolov3  # delete yolov3 in TensorFlow format

# done
```

## Other CNN Models

These are just some examples of how to convert Caffe* and Tensorflow* models to IR format. OpenVINO™ toolkit [Model Optimizer](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_prepare_model_convert_model_Converting_Model.html) documentations have more information on how to convert other models such as MXNet, ONNX, and Kaldi.

```sh
* Other names and brands may be claimed as the property of others.
```
