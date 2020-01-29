This tutorial demonstrates how to build a multimedia video processing pipeline using Gstreamer* gst-launch tool and Gstreamer Video Analytics (GVA) Plugin. After completing the exercises in the tutorial you should be able to:

- Build pipelines that perform real time inference using video files:
    - Build a simple pipeline in terminal
    - Create a multi-classification pipeline script
- Build pipelines that perform real time inference using various other video stream inputs

This document is organized as follows:

[**Section 1. GVA Pipeline**](#gva-pipeline), describes typical Gstreamer pipeline with GVA elements. This section gives a general overview of what the pipeline looks like, and the roles of each Gstreamer element in the pipeline.

[**Section 2. Exercise 1: Simple Pipeline**](#simple-pipeline), describes a scenario and how to create a simple pipeline that detects objects in a video using generated model files (.xml and .bin files) that OpenVINO<sup>&#8482;</sup> Toolkit can use to inference on. It hows how to create simple pipelines with other video stream inputs besides video file

[**Section 3. Exercise 2: Multi-Classification Pipelines**](#multi-classification-pipelines), uses the same scenario as in exercise 1, shows how to create a script that classifies different objects in a video using generated model files. Also it shows how to use script to support different video stream inputs.

[**Next Step. Advanced Usage Tutorial**](#next-step)

Prerequisite: [Getting Started Guide](Getting-Started-Guide-%5B2020.1%5D)

# Section 1. GVA Pipeline <a name="gva-pipeline"></a> 

This section gives a high level overview of what a simple Gstreamer pipeline with GVA elements looks like. The diagram below shows the data flow of these pipelines:

![Typical GVA pipeline](typical_pipeline.png)

The standard GStreamer plugins [`filesrc`](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer-plugins/html/gstreamer-plugins-filesrc.html), [`decodebin`](https://gstreamer.freedesktop.org/documentation/playback/decodebin.html?gi-language=c), and [`videoconvert`](https://gstreamer.freedesktop.org/documentation/videoconvert/index.html?gi-language=c) are used to load, decode, and convert video files to a format suitable for GVA elements. [`xvimagesink`](https://gstreamer.freedesktop.org/documentation/xvimagesink/index.html?gi-language=c#xvimagesink-page) is used to render video frames to a display after inference on each video frame is finished.

The GVA elements in this pipeline are:

- `gvadetect` element uses the provided `model` and `model-proc` to perform detection on each frame of a video file and generates regions of interest (ROIs). `gvadetect` generates region of interests (ROIs) - a list of regions where detection happened. These ROIs are used by the the next GVA element in the pipeline - `gvaclassify`.
- `gvaclassify` uses provided `model` and `model-proc` to classify on each ROI for each video frame. `model-proc` is a json file which configures output layer name and labels list. `gvaclassify` refers to this file to interpret the results correctly. 
- GVA element `gvawatermark` visualizes detection and classification results on top of a playing video.

Additional GVA elements can be added to the Gstreamer pipeline to produce more classifications, and publish inference results using `gvametaconvert` and `gvametapublish`. Refer to pipeline [Data Flow](Data-flow) to get a better understanding of how to construct a typical Gstreamer pipeline with the GVA plugin. Refer to [GVA elements](Elements) for a more detailed description of the different GVA plugin elements.


<div align="center"><img src="intro.gif" width=900/></div>

The above visualation is the result of the below pipeline and using the Data Flow described in the diagram:

```sh
gst-launch-1.0 filesrc location=cut.mp4 ! decodebin ! videoconvert ! gvadetect model=face-detection-adas-0001.xml ! gvaclassify model=emotions-recognition-retail-0003.xml model-proc=emotions-recognition-retail-0003.json ! gvawatermark ! xvimagesink sync=false
```

The video `cut.mp4` is loaded and converted to a data format suitable for Gstreamer pipeline using `filesrc`, `decodebin`, and `videoconvert`. Inference on the video using `gvadetect` and provided model are used to detect faces, and those results are used by `gvaclassify` and another model to classify different emotions.

# Section 2. Exercise 1: Build Simple Pipelines <a name="simple-pipeline"></a>

The objective of this exercise is to create simple Gstreamer pipelines that run detection using specific models in converted Intermediate Representation (IR) format on a video file. The scenario for this exercise is to detect people and vehicles in a video.

**NOTE**: </br>
__A video is need for this exercise__. Refer to [Prepare Video Files](Getting-Started-Guide-%5B2020.1%5D.md#23-prepare-video-files) from the getting started guide for how to get your own videos. Some IR models and model-proc files are already downloaded from [OMZ](Getting-Started-[R2]#download-models) in the Getting Started Guide, and they are leveraged to create the pipeline in this exercise.

Before a pipeline can be created, make sure the environments are set:

```sh
source /opt/intel/openvino/bin/setupvars.sh
source ~/gva/gst-video-analytics/scripts/setup_env.sh
source ~/gva/gst-video-analytics/scripts/setlocale.sh
```

Export the model and model_proc files for easy navigation:

```ssh
export EXERCISE1_MODEL=~/gva/data/models/intel/Security/object_detection/crossroad/0078/dldt/FP16/person-vehicle-bike-detection-crossroad-0078.xml
export EXERCISE1_MODEL_PROC=~/gva/gst-video-analytics/samples/model_proc/person-vehicle-bike-detection-crossroad-0078.json
```

<!-- ```sh
mkdir ~/exercise1
cp ~/gva/data/models/intel/Security/object_detection/crossroad/0078/dldt/person-vehicle-bike-detection-crossroad-0078.xml ~/exercise1
cp ~/gva/data/models/intel/Security/object_detection/crossroad/0078/dldt/person-vehicle-bike-detection-crossroad-0078.bin ~/exercise1
cp ~/gva/gst-video-analytics/samples/model_proc/person-vehicle-bike-detection-crossroad-0078.json ~/excercise1

cp <path/to/video/filename> ~/exercise1
``` -->

The GVA plugin elements that use inference require trained models in IR format as described in [Getting Started Guide](Getting-Started-Guide-%5B2020.1%5D.md#22-download-models-in-ir-format). The manually created model-proc `JSON` file is an optional parameter that inference elements in GVA plugin accept. These model-proc files describe model input and output layer format. The model-proc file above describes the output layer name and labels (person, vehicle, and bike) on objects it can detect. Examine the [model-proc](https://github.com/opencv/gst-video-analytics/blob/master/samples/model_proc/person-vehicle-bike-detection-crossroad-0078.json) for more details.

Create and run the pipeline:

```sh
# GST_PLUGIN_PATH and VIDEO_EXAMPLES_DIR set in the Getting Started Guide
# replace <video> with video file
gst-launch-1.0 --gst-plugin-path ${GST_PLUGIN_PATH} \
    filesrc location=$VIDEO_EXAMPLES_DIR/<video> ! decodebin ! video/x-raw ! videoconvert ! \
    gvadetect model=$EXERCISE1_MODEL model-proc=$EXERCISE1_MODEL_PROC device=CPU ! queue ! \
    gvawatermark ! fpsdisplaysink video-sink=xvimagesink sync=false
```

The pipeline is created and built with `gst-launch-1.0`, and `--gst-plugin-path` sets the path to the GVA plugin to use the GVA plugin elements. `gvadetect` uses the provided `XML` model file to find the `BIN` file in the same directory for inference, performs detection on each frame of the video, and outputs ROIs with the appropriate labels according to specifications from `model-proc`. The output ROIs are used by `gvawatermark` to visually display the detected objects and its attributes, while [`fpsdisplaysink`](https://gstreamer.freedesktop.org/documentation/debugutilsbad/fpsdisplaysink.html?gi-language=c) displays the average FPS of the pipeline, and [`xvimagesink`](https://gstreamer.freedesktop.org/documentation/xvimagesink/index.html?gi-language=c#xvimagesink-page) renders the video frames.

Congratulations, you have just built a pipeline! After running the above pipeline, detection results are displayed over the video. Persons, vehicles, and bikes should be bound by boxed with different colors. The average frame rate of the pipeline should overlay at the bottom of the video.

## Various Video Stream Inputs for Simple Pipeline [OPTIONAL] 

Gstreamer supports many multimedia technlogies, including RTSP devices and connected video devices such as web cameras; so it is possible to perform real-time inference using other video stream inputs as a video source.

### Simple Pipeline with Web Camera

To use the above pipeline with a web camera, verify the path to web camera, usually in the `/dev/` folder, and run the following pipeline with web camera:

```sh
# GST_PLUGIN_PATH and VIDEO_EXAMPLES_DIR set in the Getting Started Guide
gst-launch-1.0 --gst-plugin-path ${GST_PLUGIN_PATH} \
    v4l2src device=<path/to/device> ! decodebin ! video/x-raw ! videoconvert ! \
    gvadetect model=$EXERCISE1_MODEL model-proc=$EXERCISE1_MODEL_PROC device=CPU ! queue ! \
    gvawatermark ! fpsdisplaysink video-sink=xvimagesink sync=false
```

[`v4l2src`](https://gstreamer.freedesktop.org/documentation/video4linux2/v4l2src.html?gi-language=c) is used instead of `filesrc` to capture video from web camera.

### Simple Pipeline with RTSP devices

Verify the path to RTSP URI, and run the following pipeline with RTSP URI:

```sh
# GST_PLUGIN_PATH and VIDEO_EXAMPLES_DIR set in the Getting Started Guide
gst-launch-1.0 --gst-plugin-path ${GST_PLUGIN_PATH} \
    urisourcebin uri=<RTSP_uri> ! decodebin ! video/x-raw ! videoconvert ! \
    gvadetect model=$EXERCISE1_MODEL model-proc=$EXERCISE1_MODEL_PROC device=CPU ! queue ! \
    gvawatermark ! fpsdisplaysink video-sink=xvimagesink sync=false
```

[`urisourcebin`](https://gstreamer.freedesktop.org/documentation/playback/urisourcebin.html?gi-language=c) is used to access URIs, which in this pipeline is to access RTSP URI and use the video stream from there for inference.


# Section 3. Exercise 2: Multi-Classification Pipelines <a name="multi-classification-pipelines"></a>

This exercise demonstrates how to create pipelines with multiple classifications applied to detected ROIs. Using the same scenario as in Exercise 1, detected objects using `gvadetect` are inputs for `gvaclassify` for inference to identify other attributes in those ROIs.

__NOTE__: </br>
The same video from Exercise 1 can be used for this exercise. This exercise will be using IR files and model-proc files downloaded from OMZ like Exercise 1. 

Exercise 1 shows that pipelines can be tediously long, and can be easily automated using scripts. A script to detect different objects (person, vehicles, and bikes), classify them, and display the results is located in the `gva` folder:

```sh
~/gva/gst-video-analytics/samples/shell/vehicle_and_pedestrian_classification.sh
```

From the script above, we need to make sure to exit immediately if pipeline returns a non-zero status, and set the environment variables:

```sh
# Exit immediately if a command exits with a non-zero status.
set -e

# Set base directory to run scripts to set up environment variables and export helper functions
BASEDIR=$(dirname "$0")/../..
if [ -n ${GST_SAMPLES_DIR} ]
then
    source $BASEDIR/scripts/setup_env.sh
fi
source $BASEDIR/scripts/setlocale.sh
```

After setting up the environment variables, we must locate IR models and model-proc files that are downloaded from the [Getting Started Guide](Getting-Started-Guide-%5B2020.1%5D) to be used in this pipeline. We also need to check if a video file path is given when running the script, and set that as the file source:

<!-- The `GET_MODEL_PATH` and `PROC_PATH` helper functions from `path_extractor.sh` helps us find the models and model-proc by using the given model names. The model we are using for detection is: `person-vehicle-bike-detection-crossroad-0078`. The two models for classification are: `person-attributes-recognition-crossroad-0230` and `vehicle-attributes-recognition-barrier-0039`. The model-proc files for the models have the same name but in `.json` format. The script also checks if a second arugment is given  -->

```sh
#import GET_MODEL_PATH and PROC_PATH. Helper functions that help locate the model and model-proc files from the model names
source $BASEDIR/scripts/path_extractor.sh

# check if second argument is given. Returns an error and usage if none found
if [ -z ${1} ]; then
  echo "ERROR set path to video"
  echo "Usage: ./vehicle_and_pedestrian_classification.sh <path/to/your/video/sample>"
  exit
fi

# set second argument as the video source
FILE=${1}

#model names
MODEL1=person-vehicle-bike-detection-crossroad-0078
MODEL2=person-attributes-recognition-crossroad-0230
MODEL3=vehicle-attributes-recognition-barrier-0039

#model proc names
MODEL1_PROC=person-vehicle-bike-detection-crossroad-0078
MODEL2_PROC=person-attributes-recognition-crossroad-0230
MODEL3_PROC=vehicle-attributes-recognition-barrier-0039

#device to run Gstreamer pipeline on
DEVICE=CPU

#find model paths using model names and imported GET_MODEL_PATH
DETECT_MODEL_PATH=$(GET_MODEL_PATH $MODEL1 )
CLASS_MODEL_PATH=$(GET_MODEL_PATH $MODEL2 )
CLASS_MODEL_PATH1=$(GET_MODEL_PATH $MODEL3 )
```

Make sure the shell returns `GST_PLUGIN_PATH` and `LD_LIBRARY_PATH` for debugging, and write the pipeline:

```sh
echo Running sample with the following parameters:
echo GST_PLUGIN_PATH=${GST_PLUGIN_PATH}
echo LD_LIBRARY_PATH=${LD_LIBRARY_PATH}

gst-launch-1.0 --gst-plugin-path ${GST_PLUGIN_PATH} \
  filesrc location=${FILE} ! decodebin ! video/x-raw ! videoconvert ! \
  gvadetect   model=$DETECT_MODEL_PATH model-proc=$(PROC_PATH $MODEL1_PROC) device=$DEVICE ! queue ! \
  gvaclassify model=$CLASS_MODEL_PATH model-proc=$(PROC_PATH $MODEL2_PROC) device=$DEVICE object-class=person ! queue ! \
  gvaclassify model=$CLASS_MODEL_PATH1 model-proc=$(PROC_PATH $MODEL3_PROC) device=$DEVICE object-class=vehicle ! queue ! \
  gvawatermark ! videoconvert ! fpsdisplaysink video-sink=xvimagesink sync=false
```

`gvadetect` detects ROIs in the video, and outputs ROIs with the appropriate attributes (person, vehicle, bike) according to its model-proc. The ROIs from `gvadetect` are inputs for the `gvaclassify` models, these models classify the ROIs, and output additional attributes according to its model-proc. The `object-class` within each `gvalcassify` element tells it which ROIs to classify. The first `gvaclassify` has `object-class=person`, thus it will only classify ROIs with attribute 'person'. The ROIs with all the attributes are displayed with `gvawatermark`. See [model-proc](https://github.com/opencv/gst-video-analytics/tree/master/samples/model_proc) for the different model-procs and its input and output specifications.

Run OpenVINO<sup>&#8482;</sup> Toolkit's environment and script: <a name="run-script"></a>

```sh
source /opt/intel/openvino/bin/setupvars.sh

#from getting started guide
export MODELS_PATH=~/gva/data/models/intel:~/gva/data/models/common

#run script with a video file. 
./gva/gst-video-analytics/samples/shell/vehicle_and_pedestrian_classification.sh $VIDEO_EXAMPLES_DIR/<video>
```

After running the script, a video with bounding boxes around ROIs should appear with different labels on them.

## Multi-classification using Various Video Stream Inputs [OPTIONAL]

Sample shell script [`face_detection_and_classification.sh`](https://github.com/opencv/gst-video-analytics/blob/master/samples/shell/face_detection_and_classification.sh) located in `gva` folder supports multi-classification and various video stream inputs:

```sh
~/gva/gst-video-analytics/samples/shell/face_detection_and_classification.sh

```

 This sample script is very similar to the script we walked through above, except it uses different models to detect and classify human faces. The following part of the script allows it to handle various video stream inputs:

```sh
# Checks if input video source is a video device connected to host machine
if [[ $INPUT == "/dev/video"* ]]; then
  SOURCE_ELEMENT="v4l2src device=${INPUT}"
# Checks if input video source is from RTSP
elif [[ $INPUT == "rtsp://"* ]]; then
  SOURCE_ELEMENT="urisourcebin uri=${INPUT}"
# Else set video source from video file
else
  SOURCE_ELEMENT="filesrc location=${INPUT}"
fi
```

Usage with web camera:
```sh
./face_detection_and_classification.sh /dev/<video-device>
```

After running the sample script, a video running in default media player should pop up displaying what's captured by the web camera. When the web camera captures faces, the running video should display bounding boxes over the faces, along with classifications such as: age, expression, and gender.

Usage with RTSP device:

```sh
./face_detection_and_classification.sh rtsp://<url>
```

Refer to [shell scripts](https://github.com/opencv/gst-video-analytics/tree/master/samples/shell) or `~/gva/gst-video-analytics/samples/shell` folder for more scripts and pipeline examples.

## Next Step <a name="next-step"></a>

[Advanced Usage Tutorial](GStreamer%20Video%20Analytics%20Advanced%20Usage%20Tutorial)

```sh
* Other names and brands may be claimed as the property of others.
```
