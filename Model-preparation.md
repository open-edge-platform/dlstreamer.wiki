Video Analytics GStreamer plugins currently utilize [Intel OpenVINO™](https://software.intel.com/en-us/openvino-toolkit) as back-end for high efficiency inference on Intel CPU and accelerators (GPU, VPU, FPGA) and requires CNN model to be converted from training framework format (ex, Tensorflow or Caffe) into format optimized for inference on target device. Please refer to [Intel OpenVINO Model Optimizer](https://software.intel.com/en-us/articles/OpenVINO-ModelOptimizer) for configuration and model optimization instructions. The Model Optimizer generates two files for each model:
* .xml: Describes the network topology
* .bin: Contains the weights and biases binary data

GStreamer inference elements (gvainference/gvadetect/gvaclassify) expect .xml file path specified in mandatory property named 'model', for example pipeline of gvadetect and gvaclassify
```
gvadetect model=MODEL1_FILE_PATH.xml ! gvaclassify model=MODEL1_FILE_PATH.xml
```
and expect .bin file available for each model under same folder and same filename.

Inference elements also accept optional parameter 'model_proc' with reference to manually created .json file to describe model input and output layers format and rules for data pre-processing and post-processing, see [this folder](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/tree/master/samples/model_proc) for examples of .json files for models from [Intel Model Zoo](https://github.com/opencv/open_model_zoo)

Pipeline example including gvadetect and gvaclassify with pre-processing/post-processing rules may look like
```
gvadetect model=MODEL1_FILE_PATH.xml model-proc=MODEL1_FILE_PATH.json ! gvaclassify model=MODEL2_FILE_PATH.xml model-proc=MODEL2_FILE_PATH.json
```
If model-proc file provided, the GStreamer element performs pre-processing such as
* Color conversion into RGB or BGR format
* Image alignment, specifically face alignment according to face landmarks points

and post-processing such as
* for object detection models: extract bounding box and confidence data from the model output layer and attach to GstBuffer as [GstVideoRegionOfInterestMeta](https://github.com/GStreamer/gst-plugins-base/blob/master/gst-libs/gst/video/gstvideometa.h#L275)
* for object classification models: extract classification confidence data from the model output layer and find highest confidence, add classification label (ex, "Cat" or "Dog") to GstVideoRegionOfInterestMeta
* for other models: keep data from all output layers in raw format but mark it as specific format, for example "format=landmark_points" or "format=cosine_distance", so elements downstream in the pipeline can find and interpret correctly inference results.

The following diagram illustrates overall workflow


![gst_va_developer_flow](uploads/a444847895bd4855571cc951974fb53d/gst_va_developer_flow.png)

All samples and examples in this repository rely exclusively on models from [Intel Model Zoo](https://github.com/opencv/open_model_zoo) installed by OpenVINO distribution package, plus .json files provided in this repository, so don't require any preparation steps.
