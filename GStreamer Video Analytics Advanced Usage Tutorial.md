This tutorial demonstrates advanced usages for Gstreamer Video Analytics (GVA) Plugins. After completing the exercises in the tutorial you should be able to:

- Publish inference results to file
- Convert a deep learning model to Intermediate Representation format

**Prerequisites**:

- [Getting Started Guide](Getting-Started-Guide-%5B2020.1%5D)
- [Gstreamer Video Analytics Tutorial](GStreamer%20Video%20Analytics%20Tutorial)
  
# Publish Inference Results

This section demonstrates the use of [`gvametaconvert`](https://github.com/opencv/gst-video-analytics/wiki/gvametaconvert) along with [`gvametapublish`](https://github.com/opencv/gst-video-analytics/wiki/gvametapublish) to save inference results. We will create a script that publishes vehicle license plate detection results to a `JSON` file from a Gstreamer Pipeline using GVA elements `gvadetect`, `gvametaconvert`, `gvametapublish`.

**NOTE**:</br>
A video with vehicles that has visible license plates is needed for inference by GVA elements. This script uses IR files downloaded from OMZ like in Exercises 1 and 2.

We need to to exit immediately if pipeline returns a non-zero status, set the environment variables, and call helper function to find IR model files:

```sh
set -e

BASEDIR=$(dirname "$0")/../../..
if [ -n ${GST_SAMPLES_DIR} ]
then
    source $BASEDIR/scripts/setup_env.sh
fi
source $BASEDIR/scripts/setlocale.sh

#import GET_MODEL_PATH and PROC_PATH. Helper functions that help locate the model and model-proc files from the model names
source $BASEDIR/scripts/path_extractor.sh
```

After setting the environment variables and getting the helper functions, we need to check if a video file path is given when running the script, and set that as the file source. If video path is not given, we need to return an error and a usage statement. Optional third and fourth arguments are checked, and are set to output file -- newly created file with inference results, and output format -- format the pubished results are in, to be used by `gvametapublish`. If the third and fourth arguments are not given, use the default values. The helper function is also used to find the correct model after downloading from OMZ.

```sh
# check if second argument is given. Returns an error and usage if none found
if [ -z ${1} ]; then
  echo "ERROR set path to video"
  echo "Usage: ./vehicle_detection_publish_file.sh <path/to/your/video/sample>"
  exit
fi

# set second argument as the video source
FILE=${1}

# model name
MODEL=vehicle-license-plate-detection-barrier-0106

# set third argument as the output file 
OUTFILE=${2:-"metapublish_report.json"}

#set fourth argument as the output format
OUTFORMAT=${3:-"batch"}  # values: batch, stream

#find model path using model name and helper function GET_MODEL_PATH
DETECT_MODEL_PATH=$(GET_MODEL_PATH $MODEL)
```

Write the pipeline:

```sh
# Note that two pipelines create instances of singleton element 'inf0', so we can specify parameters only in first instance
gst-launch-1.0 --gst-plugin-path ${GST_PLUGIN_PATH} \
    filesrc location=$FILE ! decodebin ! video/x-raw ! videoconvert ! \
    gvadetect inference-id=inf0 model=$DETECT_MODEL_PATH device=CPU every-nth-frame=1 batch-size=1 ! queue ! \
    gvawatermark ! videoconvert ! fakesink \
    filesrc location=${FILE} ! decodebin ! video/x-raw ! videoconvert ! gvadetect inference-id=inf0 ! \
    gvametaconvert converter=json method=all ! \
    gvametapublish method=file filepath=${OUTFILE} outputformat=${OUTFORMAT}  ! \
    queue ! gvawatermark ! videoconvert ! fakesink
```

`gvametaconvert` uses optional parameters `converter=json` to convert inferenced data to `GstGVAJSONMeta`, a custom data structure that represents `JSON` metadata. `gvametapublish` uses optional parameters `method=file` to publish inference results to a file, and `filepath=${OUTFILE}`, to designate the file that stores the inference results. </br>

The above pipeline takes the output `GstGVAJSONMeta` from `gvametaconvert` and saves it into a newly created file represented by `${OUTFILE}`. Visit GVA elements [`gvametaconvert`](gvametaconvert) and [`gvametapublish`](gvametapublish) documentations for more information about those gva elements and their optional parameters.

Run the script along with the needed arguments, and wait for the pipeline to finish running, indicated by the terminal messagges. After the pipeline finishes running, a `JSON` file with inference results is created. The script above can be found in the [`metapublish`](https://github.com/opencv/gst-video-analytics/blob/master/samples/shell/metapublish/vehicle_detection_publish_file.shfolder) folder of GVA plugins sample scripts. The same folder also shows how to publish results to Kafka* and MQTT*.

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

## Use Caffe* models <a name="use-caffe-models"></a>

### Example 1. Run object detection with ssd300 model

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

# run object detection sample
cd ~/gva/gst-video-analytics  # was cloned on step 2.1 of current instruction
source /opt/intel/openvino/bin/setupvars.sh
./samples/shell/object_detection_ssd.sh $VIDEO_EXAMPLES_DIR/your-video
```

### Example 2. Run object detection with mobilenet-ssd model

```sh
mkdir -p ~/gva/data/models/non_ir/mobilenet-ssd  # to hold downloads
cd ~/gva/open_model_zoo/tools/downloader  # was cloned on step 2.2 of current instruction
python3 downloader.py --name mobilenet-ssd -o ~/gva/data/models/non_ir/mobilenet-ssd  # download mobilenet-ssd

# convert model
cd ~/gva/dldt/model-optimizer  # was cloned on step 5.1 of current instruction
python3 mo.py --framework caffe --input_model ~/gva/data/models/non_ir/mobilenet-ssd/object_detection/common/mobilenet-ssd/caffe/mobilenet-ssd.caffemodel --input_proto ~/gva/data/models/non_ir/mobilenet-ssd/object_detection/common/mobilenet-ssd/caffe/mobilenet-ssd.prototxt --data_type FP32 --mean_values data[127.5,127.5,127.5] --scale_values data[127.50223128904757] --output_dir ~/gva/data/models/common/mobilenet-ssd-fp32/

rm -rf ~/gva/data/models/non_ir/mobilenet-ssd  # delete mobilenet-ssd in Caffe format

# run object detection sample
cd ~/gva/gst-video-analytics  # was cloned on step 2.1 of current instruction
source /opt/intel/openvino/bin/setupvars.sh
./samples/shell/object_detection_and_transcode.sh $VIDEO_EXAMPLES_DIR/your-video
```

## Use TensorFlow* models <a name="use-tensorflow-models"></a>

### Example 1. Run object detection with Yolov3 model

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

# Run object detection sample
cd ~/gva/gst-video-analytics  # was cloned on step 2.1 of current instruction
source /opt/intel/openvino/bin/setupvars.sh
./samples/cpp/object_detection_demo_yolov3_async/build_and_run.sh $VIDEO_EXAMPLES_DIR/your-video
```

## Other CNN Models

These are just some examples of how to convert Caffe* and Tensorflow* models to IR format. OpenVINO™ toolkit [Model Optimizer](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_prepare_model_convert_model_Converting_Model.html) documentations have more information on how to convert other models such as MXNet, ONNX, and Kaldi.

```sh
* Other names and brands may be claimed as the property of others.
```
