Two custom Metadata types registered by Inference plugins
1. [GstGVATensorMeta](https://github.intel.com/video-analytics/gstreamer-plugins/blob/master/gst/common/gva_tensor_meta.h)
2. [GstGVADetectionMeta](https://github.intel.com/video-analytics/gstreamer-plugins/blob/master/gst/common/gva_detection_meta.h)

All Inference elements create one (or multiple, if model with multiple outputs) GstGVATensorMeta metadatas containing binary data of all model output layers, then attaches metadatas to video frame.

The gvadetect element only supports object detection models and additionally converts the binary tensort into GstGVADetectionMeta with list all objects detected and attributes such as bounding box coordinates, object class, confidence.

The gvametaconvert element takes text file with label strings as one of parameters, and capable to convert binary data in GstGVATensorMeta into human readable attributes in text form.

The following table summarizes the input and output of various elements

| GStreamer element | Description | INPUT | OUTPUT |
| --- | --- | --- | --- |
| gvainference | Generic inference| GstBuffer | INPUT + GvaTensorMeta |
| gvadetect| Object detection| GstBuffer| INPUT [+ GvaDetectionMeta] |
| gvatracker| Object tracking| GstBuffer [+GvaDetectionMeta]| INPUT + GvaDetectionMeta |
| gvaclassify| Object classification| GstBuffer + GvaDetectionMeta| INPUT + { GvaTensorMeta } |
| gvametaconvert| Metadata conversion| GstBuffer + GvaTensorMeta| modified GvaDetectionMeta |
| gvawatermark| Overlay| GstBuffer + GvaDetectionMeta + GvaTensorMeta | - |

