# DL Streamer Tutorial

In this tutorial, you will learn how to build video analytics pipelines using DL Streamer's GStreamer Video Analytics (GVA) plugin.

* [About GStreamer](#about-gstreamer)
* [Introduction to DL Streamer](#introduction-to-dl-streamer)
* [Tutorial Setup](#tutorial-setup)
* [Exercise 1 - Build object detection pipeline](#object_detection)
* [Exercise 2 - Build object classification pipeline](#object-classification)
* [Exercise 3 - Use object tracking to improve performance](#object-tracking)
* [Exercise 4 - Publish the inference results to a `.json` file](#result-publishing)

## About GStreamer
In this section we introduce basic GStreamer<sup>*</sup> concepts that you will use in the rest of the tutorial. If you are already familiar with GStreamer feel free to skip ahead to the next section - [Introduction to DL Streamer](#gva-pipeline).

[GStreamer](https://gstreamer.freedesktop.org/) is a flexible, fast and multiplatform open-source multimedia framework. It has an easy to use command line tool for running pipelines, as well as an API with bindings in C, Python, Javascript and more. In this tutorial we will use the GStreamer command line tool gst-launch-1.0. For more information and examples please refer to the online documentation [gst-launch-1.0](https://gstreamer.freedesktop.org/documentation/tools/gst-launch.html?gi-language=c).

### Pipelines
The command line tool gst-launch-1.0 enables developers to describe media analytics pipeline as a series of connected elements. The list of elements, their configuration properties, and their connections are all specified as a list of strings seperated by exclamation marks (!). gst-launch-1.0 parses the string and instantiates the software modules which perform the individual media analytics operations. Internally the GStreamer library constructs a pipeline object that contains the individual elements and handles common operations such as clocking, messaging, and state changes.

Example: gst-launch-1.0 videotestsrc ! ximagesink

### Elements
An [element](https://gstreamer.freedesktop.org/documentation/application-development/basics/elements.html?gi-language=c) is the fundamental building block of a pipeline. Elements perform specific operations on incoming frames and then push the resulting frames downstream for further processing. Elements are linked together textually by exclamation marks (!) with the full chain of elements representing the entire pipeline. Each element will take data from its upstream element, process it and then output the data for processing by the next element.

Elements designated as source elements provide input into the pipeline from external sources. In this tutorial we use the [filesrc](https://gstreamer.freedesktop.org/documentation/coreelements/filesrc.html?gi-language=c#filesrc) element that reads input from a local file.

Elements designated as sink elements represent the final stage of a pipeline. As an example, a sink element could write transcoded frames to a file on the local disk or open a window to render the video content to the screen or even restream the content via rtsp. We will use the standard [xvimagesink](https://gstreamer.freedesktop.org/documentation/xvimagesink/index.html?gi-language=c) element to render the video frames on a local display.

We will also use the [decodebin](https://gstreamer.freedesktop.org/documentation/playback/decodebin.html#decodebin) utility element. The decodebin element constructs a concrete set of decode operations based on the given input format and the decoder and demuxer elements available in the system. At a high level the decodebin abstracts the individual operations required to take encoded frames and produce raw video frames suitable for image transformation and inferencing.

[**TODO**: confirm usage of videoconvert] Sometimes the next step in the pipeline after decoding is color space conversion which is handled by the [videoconvert](https://gstreamer.freedesktop.org/documentation/videoconvert/index.html?gi-language=c#videoconvert) element. It will convert the video to a format understood by the video sink.

### Properties
Elements are configured using key-value pairs called properties. As an example, the filesrc element has a property named <span style="font-family:Courier New; font-size:1em;">location</span> which specifies the file path for input.

Example: <span style="font-family:Courier New; font-size:1em;">filesrc location=cars_1900.mp4</span>

The documentation for each element, which can be viewed using the command line tool <span style="font-family:Courier New; font-size:1em;">gst-inspect-1.0</span>, describes its properties as well as the valid range of values for each property.

## Introduction to DL Streamer 

Deep Learning(DL) Streamer is an easy way to construct media analytics pipelines using Intel® Distribution of OpenVINO™ toolkit. It leverages the open source media framework GStreamer to provide optimized media operations and [Deep Learning Inference Engine](https://docs.openvinotoolkit.org/latest/openvino_docs_IE_DG_inference_engine_intro.html) from OpenVINO™ Toolkit to provide optimized inference. 

The elements packaged in the DL Streamer binary release, part of Intel® Distribution of OpenVINO™ toolkit, can be divided into three categories:
* Elements for optimized streaming media operations (usb and ip camera support, file handling, decode, color-space-conversion, scaling, encoding, rendering, etc.). These elements are developed by the larger GStreamer community.
* Elements that use the Deep Learning Inference Engine from OpenVINO™ Toolkit or OpenCV for optimized video analytics (detection, classification, tracking). These elements are provided as part of the DL Streamer's GVA plugin.
* Elements that convert and publish inference results to the screen as overlaid bounding boxes, to a file as a list of JSON Objects, or to popular message brokers (Kafka or MQTT) as JSON messages. These elements are provided as part of the DL Streamer's GVA plugin.

The elements in the last two categories above are part of DL Streamer's GVA plugin and start with the prefix 'gva'. We will describe the 'gva' elements used in this tutorial with some important properties here. Refer to [DL Streamer elements](Elements) page for more details.

* [gvadetect](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/gvadetect) - Runs detection with the Inference Engine from OpenVINO™ Toolkit. We will use it to detect vehicles in a frame and output their bounding boxes aka Regions of Interest (ROI).
	* model - path to the inference model network file
	* device - device to run inferencing on
	* inference-interval - interval between inference requests, the bigger the value, the better the throughput. i.e. setting this property to 1 would mean run detection on every frame while setting it to 5 would run detection on every fifth frame.
* [gvaclassify](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/gvaclassify) - Runs classification with the Inference Engine from OpenVINO™ Toolkit. We will use it to label the bounding boxes, that gvadetect outputs, with the type and color of the vehicle.
	* model - path to the inference model network file
	* model-proc - path to the model-proc file. A model-proc file describes the model input and output layer format. The model-proc file in this tutorial describes the output layer name and labels (person, vehicle, and bike) on objects it detects. See [model-proc](https://github.com/openvinotoolkit/dlstreamer_gst/blob/master/samples/model_proc/person-vehicle-bike-detection-crossroad-0078.json) for more information.
	* device - device to run inferencing on
* [gvatrack](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/gvatrack) - Identifies objects in frames where detection is skipped and assigns unique ID to objects. This allows us to run object detection on fewer frames and increases overall throughput while still tracking the position and type of objects in every frame.
* [gvawatermark](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/gvawatermark) - Overlays detection and classification results on top of video data. We will do exeactly that. Parse the detected vehicle results metadata and create a video frame rendered with the bounding box aligned to the vehicle position; parse the classified vehicle result and label it on the bounding box.

In addition to `gvadetect` and `gvaclassify`, you can use `gvainference` for running inferene with any CNN model not supported by gvadetect or gvaclassify. Also, instead of visualizing the inference results, as shown in this tutorial, you can publish them to MQTT, Kafka or a file using `gvametaconvert` and `gvametapublish` of DL Streamer's GVA plugin. 


## Tutorial Setup

1. Install DL Streamer by following the [install-guide](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/Install-Guide). 

2. Set the environment variables:
	* Set OpenVINO&trade; Toolkit environment variables
		```sh
		source /opt/intel/openvino_2021/bin/setupvars.sh
		```
	* If you installed DL Streamer using Intel&reg; Distribution of OpenVINO&trade;  Toolkit, DL Streamer envirorment variables are included in the above script. Otherwise, run the following command to set DL Streamer environment variables.
		```sh
		source ~/gva/gst-video-analytics/scripts/setup_env.sh
		```
	<b>Note</b>: You must set the environment variables each time you open a new shell unless you added the variables to the `.bashrc` file. See [Set the environment variables](https://docs.openvinotoolkit.org/latest/_docs_install_guides_installing_openvino_linux.html#set-the-environment-variables).

3. Download the models from [Open Model Zoo](https://github.com/openvinotoolkit/open_model_zoo)
	```sh
	${INTEL_OPENVINO_DIR}/data_processing/dl_streamer/samples/download_models.sh
	```
	OR 
	```sh
	~/gva/gst-video-analytics/samples/download_models.sh
	```
4. Export the `model` and `model_proc` files for detection and classification:
	```sh
	export DETECTION_MODEL=${MODELS_PATH}/intel/person-vehicle-bike-detection-crossroad-0078/FP32/person-vehicle-bike-detection-crossroad-0078.xml
	export DETECTION_MODEL_PROC=${INTEL_OPENVINO_DIR}/data_processing/dl_streamer/samples/gst_launch/vehicle_pedestrian_tracking/model_proc/person-vehicle-bike-detection-crossroad-0078.json
	export VEHICLE_CLASSIFICATION_MODEL=${MODELS_PATH}/intel/vehicle-attributes-recognition-barrier-0039/FP32/vehicle-attributes-recognition-barrier-0039.xml
	export VEHICLE_CLASSIFICATION_MODEL_PROC=${INTEL_OPENVINO_DIR}/data_processing/dl_streamer/samples/gst_launch/vehicle_pedestrian_tracking/model_proc/vehicle-attributes-recognition-barrier-0039.json
	```
	OR
	```sh
	export DETECTION_MODEL=${MODELS_PATH}/intel/person-vehicle-bike-detection-crossroad-0078/FP32/person-vehicle-bike-detection-crossroad-0078.xml
	export DETECTION_MODEL_PROC=~/gva/gst-video-analytics/samples/gst_launch/vehicle_pedestrian_tracking/model_proc/person-vehicle-bike-detection-crossroad-0078.json
	export VEHICLE_CLASSIFICATION_MODEL=${MODELS_PATH}/intel/vehicle-attributes-recognition-barrier-0039/FP32/vehicle-attributes-recognition-barrier-0039.xml
	export VEHICLE_CLASSIFICATION_MODEL_PROC=~/gva/gst-video-analytics/samples/gst_launch/vehicle_pedestrian_tracking/model_proc/vehicle-attributes-recognition-barrier-0039.json
	```

	If you want to use your own models, you need to first convert them in the IR (Intermediate Representation) format. For detailed instructions to convert models, [look here](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_prepare_model_convert_model_tf_specific_Convert_YOLO_From_Tensorflow.html)


4. Export the video file path:
	
	You may download a sample video from the [here](https://github.com/intel-iot-devkit/sample-videos/raw/master/person-bicycle-car-detection.mp4). If you provide your own video file as an input, please make sure that it is in h264 or mp4 format. You can also download and use freely licensed content from the websites such as Pexels. Any video with cars, pedestrians can be used with the exercise.
	```sh
	# This tutorial uses ~/path/to/video as the video path and FILENAME as the placeholder for a video file name. 
	# Change this information to fit your setup.
	export VIDEO_EXAMPLE=~/path/to/video/FILENAME
	```

## Exercise 1 - Build object detection pipeline <a name="object_detection"></a>

This exercise helps you create a GStreamer pipeline that will perform object detection using `gvadetect` element and Intermediate Representation (IR) formatted object detection model. It provides two optional add-ons to show you how to use video from a Web camera stream and an RTSP URI.  

This exercise introduces you to using the following DL Streamer elements:
* gvadetect 
* gvawatermark

### Pipeline
We will create a pipeline to detect people and vehicles in a video. The pipeline will accept a video file input, decode it and run vehicle detection. It will overlay the bounding boxes for detected vehicles on the video frame and render the video to local device.

Run the below pipeline at the command prompt and review the output:

```sh
gst-launch-1.0 \
filesrc location=${VIDEO_EXAMPLE} ! decodebin ! \
video/x-raw ! videoconvert ! \
gvadetect model=${DETECTION_MODEL} model_proc=${DETECTION_MODEL_PROC} device=CPU ! queue ! \
gvawatermark ! fpsdisplaysink video-sink=xvimagesink sync=false
```

**Expected output**: You will see your video overlayed by bounding boxes around persons, vehicles, and bikes.

In addition to the elements described in the first two section, the pipeline uses [`fpsdisplaysink`](https://gstreamer.freedesktop.org/documentation/debugutilsbad/fpsdisplaysink.html?gi-language=c) to display the average FPS of the pipeline.

You're done building and running this pipeline. To expand on this exercise, use one or both add-ons to this exercise to select different video sources. If the add-ons don't suit you, jump ahead to start [Exercise 2](#object-classification).

#### Pipeline with a Web Camera Video Stream Input (First optional add-on to Exercise 1)

GStreamer supports connected video devices, like Web cameras, which means you use a web camera to perform real-time inference.

In order to use web camera as an input, we will replace the `filesrc` element in the object detection pipeline with [`v4l2src`](https://gstreamer.freedesktop.org/documentation/video4linux2/v4l2src.html?gi-language=c) element, that is used for capturing video from webcams. Before running the below updated pipeline, check the web camera path and update it in the pipeline. The web camera stream is usually in the `/dev/` directory. 

Object detection pipeline using Web camera:

```sh
# Change <pat-to-video> below by your web camera device path
gst-launch-1.0 \
v4l2src device=<path-to-device> ! decodebin ! video/x-raw ! videoconvert ! \
gvadetect model=${DETECTION_MODEL} model_proc=${DETECTION_MODEL_PROC} device=CPU ! queue ! \
gvawatermark ! fpsdisplaysink video-sink=xvimagesink sync=false
```

#### Pipeline with an RTSP Input (Second optional add-on to Exercise 1)

In order to use RTSP source as an input, we will replace the `filesrc` element in the object detection pipeline  with [`urisourcebin`](https://gstreamer.freedesktop.org/documentation/playback/urisourcebin.html?gi-language=c) to access URIs. Before running the below updated pipeline, replace '<RTSP_uri>' with your RTSP URI and verify the RSTP URL. 

Object detection pipeline using RTSP URI:

```sh
# Change <RTSP_uri> below by your RTSP URL
gst-launch-1.0 \
urisourcebin uri=<RTSP_uri> ! decodebin ! video/x-raw ! videoconvert ! \
gvadetect model=${DETECTION_MODEL} model_proc=${DETECTION_MODEL_PROC} device=CPU ! queue ! \
gvawatermark ! fpsdisplaysink video-sink=xvimagesink sync=false
```

## Exercise 2: Build object classification pipeline <a name="object-classification"></a>

This exercise helps you create a GStreamer pipeline that will perform object classification  on the ROIs detected by  `gvadetect` using `gvaclassify` element and Intermediate Representation (IR) formatted object classification model.

This exercise uses the following DL Streamer elements:
* gvadetect
* gvaclassify
* gvawatermark

### Pipeline
We will create a pipeline to detect people and vehicles in a video and classify the detected people and vehicle to provide additional attributes. 

Run the below pipeline at the command prompt and review the output:

```sh
gst-launch-1.0 \
filesrc location=${VIDEO_EXAMPLE} ! decodebin ! video/x-raw ! \ 
videoconvert ! \
gvadetect model=${DETECTION_MODEL} model_proc=${DETECTION_MODEL_PROC} device=CPU ! queue ! \
gvaclassify model=${VEHICLE_CLASSIFICATION_MODEL} model-proc=${VEHICLE_CLASSIFICATION_MODEL_PROC} device=CPU object-class=vehicle ! queue ! \
gvawatermark ! fpsdisplaysink video-sink=xvimagesink sync=false
```
**Expected output**: Persons, vehicles, and bikes are bound by colored boxes, and detection results as well as classification attributes such as vehicle type and color are displayed as video overlays.

In the above pipeline:

1. `gvadetect` detects the ROIs in the video and outputs ROIs with the appropriate attributes (person, vehicle, bike) according to its model-proc. 
2. `gvadetect` ROIs are used as inputs for the `gvaclassify` model.
3. `gvaclassify` classifies the ROIs and outputs additional attributes according to model-proc:
	* `object-class` tells `gvalcassify` which ROIs to classify. 
	* `object-class=vehicle` classifies ROIs with 'vehicle' attribute only.
4. `gvawatermark` displays the ROIs and their attributes.

See [model-proc](https://github.com/openvinotoolkit/dlstreamer_gst/tree/master/samples/model_proc) for the model-procs and its input and output specifications.

## Exercise 3: Use object tracking to improve performance <a name="object-tracking"></a>
This exercise helps you create a GStreamer pipeline that will use object tracking for reducing the fequency of object detection and classification, thereby increasing the throughput, using `gvatrack`.

This exercise uses the following DL Streamer elements:
* gvadetect
* gvaclassify
* gvatrack
* gvawatermark

### Pipeline
We will use the same pipeline as in exercise 2, for detecting and classifying vehicle and people. We will add `gvatrack` element after `gvadetect`and before `gvaclassify` to track objects. `gvatrack` will assign object IDs and provide updated ROIs in between detections. We will also specify parameters of `gvadetect` and `gvaclassify` elements to reduce frequency of detection and classification. 

Run the below pipeline at the command prompt and review the output:

```sh
gst-launch-1.0 \
filesrc location=${VIDEO_EXAMPLE} ! decodebin ! video/x-raw ! \ 
videoconvert ! \
gvadetect model=${DETECTION_MODEL} model_proc=${DETECTION_MODEL_PROC} device=CPU inference-interval=10 ! queue ! \
gvatrack tracking-type=short-term ! queue ! \
gvaclassify model=${VEHICLE_CLASSIFICATION_MODEL} model-proc=${VEHICLE_CLASSIFICATION_MODEL_PROC} device=CPU object-class=vehicle reclassify-interval=10 ! queue ! \
gvawatermark ! fpsdisplaysink video-sink=xvimagesink sync=false
```
**Expected output**: Persons, vehicles, and bikes are bound by colored boxes, and detection results as well as classification attributes such as vehicle type and color are displayed as video overlays, same as exercise 2. However, notice the increase in the FPS of the pipeline. 

In the above pipeline:

1. `gvadetect` detects the ROIs in the video and outputs ROIs with the appropriate attributes (person, vehicle, bike) according to its model-proc **on every 10th frame, due to `inference-interval=10`**.
2. `gvatrack` tracks each object detected by `gvadetect`.
2. `gvadetect` ROIs are used as inputs for the `gvaclassify` model.
3. `gvaclassify` classifies the ROIs and outputs additional attributes according to model-proc, **but skips classification for already classified objects for 10 frames, using tracking information from `gvatrack` to determine whether to classify an object**:
	* `object-class` tells `gvalcassify` which ROIs to classify. 
	* `object-class=vehicle` classifies ROIs that have the 'vehicle' attribute.
	* `reclassify-interval` determines how often to reclassify tracked objects. Only valid when used in conjunction with gvatrack.
4. `gvawatermark` displays the ROIs and their attributes. 

You're done building and running this pipeline. The next exercise shows you how to publish your results to a .`.json`.
	
## Exercise 4: Publish Inference Results <a name="result-publishing"></a>

This exercise extends the pipeline to publish your detection and classification results to a `.json` file from a GStreamer pipeline.

This exercise uses the following DL Streamer elements:
* gvadetect
* gvaclassify
* gvametaconvert
* gvametapublish

### Setup
One additional setup step is required for this exercise, to export the output file path:
```sh
# Replace <path-to-FILENAME> with path to your file before running the below command.
export OUTFILE=<path-to-FILENAME>
```

### Pipeline
We will use the same pipeline as in exercise 2 for detecting and classifying vehicle and people. However, instead of overlaying the results and rendering them to a screen, we will send them to a file in JSON format.

Run the below pipeline at the command prompt and review the output:

```sh
gst-launch-1.0 \
filesrc location=${VIDEO_EXAMPLE} ! decodebin ! video/x-raw ! \ 
videoconvert ! \
gvadetect model=${DETECTION_MODEL} model_proc=${DETECTION_MODEL_PROC} device=CPU ! queue ! \
gvaclassify model=${VEHICLE_CLASSIFICATION_MODEL} model-proc=${VEHICLE_CLASSIFICATION_MODEL_PROC} device=CPU object-class=vehicle ! queue ! \
gvametaconvert converter=json method=all ! \
gvametapublish method=file filepath=${OUTFILE} outputformat=stream  ! \
fakesink
```
	
**Expected output**: After the pipeline completes, a JSON file of the inference results is available. Review the JSON file.

In the above pipeline:
- `gvametaconvert` uses the optional parameter `converter=json` to convert inferenced data to `GstGVAJSONMeta`. 
- `GstGVAJSONMeta` is a custom data structure that represents JSON metadata. 
- `gvametapublish` uses the optional parameter `method=file` to publish inference results to a file.
- `filepath=${OUTFILE}` is a JSON file to which the inference results are published.

For publishing the reults to MQTT or Kafka, please refer to the [metapublish samples](https://github.com/openvinotoolkit/dlstreamer_gst/tree/master/samples/gst_launch/metapublish).

You have completed this tutorial. Now, start creating your video analytics pipeline with DL Streamer! 


# Next Steps

[Samples overview](samples)

[DL Streamer elements](Elements)

```
* Other names and brands may be claimed as the property of others.
```
