# 1. Model files format used by OpenVINO™ Toolkit <a name="openvino-format"></a>

Video Analytics GStreamer plugins utilize [Intel® Distribution of OpenVINO™ Toolkit](https://software.intel.com/en-us/openvino-toolkit) as back-end for high efficiency inference on Intel CPU and accelerators (GPU, VPU, FPGA) and require CNN model to be converted from training framework format (ex, Tensorflow or Caffe) into format optimized for inference on target device.
The model format used by OpenVINO™ Toolkit consists of two files
- .xml: Small file with description of the network topology in XML language
- .bin: Binary file (potentially big) with model weights
Also such format can be called as Intermediate Representation (IR) format.

You can either
1. Choose model(s) from extensive set of pre-trained models available in [**Intel Model Zoo**](https://github.com/openvinotoolkit/open_model_zoo) (already in IR format), or
2. Use [**Model Optimizer from OpenVINO™ Toolkit**](https://software.intel.com/en-us/articles/OpenVINO-ModelOptimizer) tool for converting your model from training framework format (ex, Tensorflow) into IR format

In case of pre-trained model from Intel Model Zoo, consider handy tool
[**Model Downloader**](https://docs.openvinotoolkit.org/latest/_tools_downloader_README.html)
to facilitate model downloading process.

In case of converting custom model, you can optionally utilize
[**Post-Training Optimization Toolkit**](https://docs.openvinotoolkit.org/latest/_README.html)
for converting the model into performance efficient and more hardware-friendly representation, for example quantize from 32-bit floating point precision into 8-bit integer precision.
This gives significant performance boost (up to 4x) on some hardware platforms including CPU, with only minor accuracy drop.

If you prefer graphical UI over command-line tools, consider web-based tool
[**OpenVINO™ Toolkit DL Workbench**](https://docs.openvinotoolkit.org/latest/_docs_Workbench_DG_Introduction.html) which provides all the functionality mentioned above and more in web-browser graphical interface 
* download pre-trained model
* convert model from training framework format
* dequantize into INT8 precision with accuracy checking
* profile per-layer performance
* tune hyper parameters for throughput vs latency tradeoff

# 2. Model pre- and post-processing specificaiton file <a name="model-proc"></a>

GStreamer inference plugins are capable to optionally perform certain pre- and post-processing operations before/after inference.

Supported pre-processing operations
- Color conversion into model input layer format (typically RGB or BGR)
- Image alignment, specifically face alignment according to face landmarks points

Supported post-processing operations
- for **object detection** models: extract bounding box and confidence data from the model output layer and attach to GstBuffer as [GstVideoRegionOfInterestMeta](https://github.com/GStreamer/gst-plugins-base/blob/master/gst-libs/gst/video/gstvideometa.h#L275). Supported object detection models
    * SSD-like models
    * Yolo v2
    * Yolo v3
- for **object classification** models: extract classification confidence data from the model output layer, find label(s) with highest confidence (ex, "Cat" or "Dog") or extract classification result by specified rule, and attach to object's GstVideoRegionOfInterestMeta
- for other models: attach tensor data from all output layers in raw binary format and optionally tag the data format, for example "format=landmark_points" or "format=cosine_distance", so that downstream elements can find and interpret correctly inference results.

The post-processing is optional and enabled if either
* GStreamer element automatically detected model output format (currently only for SSD-like object detection models), or
* property 'model_proc' explicitly set in inference element with reference to manually created .json file

See [this folder](https://github.com/openvinotoolkit/dlstreamer_gst/tree/master/samples/model_proc) for examples of .json files for various models from [Intel Model Zoo](https://github.com/openvinotoolkit/open_model_zoo) and some public models.

As most computer vision models trained in BGR input format, this format assumed as default if pre-processing section skipped in the .json file or .json not specified.

# 3. Specify model files in GStreamer elements

The .xml model file path specified in mandatory property 'model' of GStreamer inference elements gvainference/gvadetect/gvaclassify.
For example pipeline with object detection (gvadetect) and classification (gvaclassify)
```sh
gvadetect model=MODEL1_FILE_PATH.xml ! gvaclassify model=MODEL1_FILE_PATH.xml
```
The .bin file expected to be located under same folder as .xml file, same filename but different extension .bin.

Pipeline example including gvadetect and gvaclassify with pre-processing/post-processing rules may look like
```sh
gvadetect model=MODEL1_FILE_PATH.xml model-proc=MODEL1_FILE_PATH.json ! gvaclassify model=MODEL2_FILE_PATH.xml model-proc=MODEL2_FILE_PATH.json
```

# 4. Workflow diagram
The following diagram illustrates overall workflow

![gst_va_developer_flow](uploads/a444847895bd4855571cc951974fb53d/gst_va_developer_flow.png)
