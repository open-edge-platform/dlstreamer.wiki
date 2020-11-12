VCAC-A (Visual Cloud Accelerator Card – Analytics) is PCIe form factor accelerator card containing Intel® Core™ i3 CPU with integrated GPU and twelve Intel® Movidius™ Myriad™ X Vision Processing Unit devices for highly-efficient inference.
https://www.intel.com/content/dam/www/public/us/en/documents/datasheets/media-analytics-vcac-a-accelerator-card-by-celestica-datasheet.pdf

Let's review example of GStreamer pipeline optimized for VCAC-A
```
export FILE=/path/to/video/file.mp4
export DETECTION_MODEL=/path/to/detection/model.xml
export CLASSIFICATION_MODEL=/path/to/detection/model.xml

gst-launch-1.0 filesrc location=$FILE ! \
  qtdemux ! vaapih264dec ! vaapipostproc brightness=0.0001 ! video/x-raw(memory:VASurface) ! queue ! \
  gvadetect   model-instance-id=id0 nireq=32 model=$DETECTION_MODEL device=MULTI:HDDL,GPU pre-process-backend=vaapi ! queue ! \
  gvaclassify model-instance-id=id1 nireq=32 model=$CLASSIFICATION_MODEL model-proc=$CLASSIFICATION_MODEL_PROC device=MULTI:HDDL,GPU pre-process-backend=vaapi ! queue ! \
  gvafpscounter ! fakesink async=false"
```

# 1. Video decode - offload to GPU
Refer to [this page](https://gstreamer.freedesktop.org/documentation/vaapi/index.html?gi-language=c) for list of GPU-accelerated video decode elements based on VAAPI interface.

The **decodebin** or **vaapidecodebin** elements are capable to automatically detect codec and dispatch to corresponding VAAPI decoder.
Alternatively you can explicitly create pipeline with demuxer (for example **qtdemux**) and specific VAAPI decoder (for example **vaapih264dec**) as shown on example above.

# 2. Video pre-processing - offload to GPU
If GVA inference elements built with ENABLE_VAAPI cmake configuration parameter, you can optionally insert **vaapipostproc** element with 'brightness=0.0001' or any other parameter for fake video conversion to ensure that inference runs on separate image pool and doesn't block VAAPI decoder, and use '**! video/x-raw(memory:VASurface) !**' filter to ensure that buffers passed to inference elements resides in video memory without copying to system memory.

If GVA inference elements built without ENABLE_VAAPI cmake configuration parameter, inference elements only support system memory buffers **video/x-raw**, but you can use **vaapipostproc** for downsizing video to smaller resolution of model input layer to minimize GPU to CPU copying overhead, for example '**! vaapipostproc width=300 height=300 ! video/x-raw !**' assuming model input is 300x300. Note that running gvadetect+gvaclassify chain on downsized video may degrade classification accuracy, so vaapipostproc with downsize only recommended for workloads with object detection without obejct classification.

# 3. Inference - offload to VPU or VPU+GPU
Use Model Optimizer from OpenVINO™ Toolkit for converting model into FP16 precision supported by Inference Engine from OpenVINO™ Toolkit on both VPU and GPU devices.

Set **device=HDDL** property in gvainference/gvadetect/gvaclassify elements for offloading inference to twelve VPUs, or set **device=MULTI:HDDL,GPU** for load balancing the inference between VPUs and GPU.

If GVA inference elements built with ENABLE_VAAPI cmake configuration parameter, set **pre-process-backend=vaapi** to ensure that inference elements gvainference/gvadetect/gvaclassify utilize VAAPI acceleration if resize or/and color conversion pre-processing required before inference.

Optimal number of inference requests (**nireq** property) is around 32 to ensure enough parallelization between twelve VPUs and GPU. If run multiple processes or containers, divide 32 by number processes/containers.

If process multiple streams/cameras in single process, set property **model-instance-id=UNIQUE_ID** for redirecting all streams inference to single Inference Engine instance with single queue of inference requests.

# 4. Sink element
Pipeline example above ends by **gvafpscounter** for dumping FPS measurements to console every second and **fakesink** to discard all video frames and inference results.

Replace these elements with **metapublish** or **gvawatermark** for publishing inference results to message bus or overlay visualization.
