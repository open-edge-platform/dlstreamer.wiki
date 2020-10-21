| Element | Description |
| --------| ----------- |
| [gvadetect](gvadetect) | Performs object detection using SSD-like (including MobileNet-V1/V2 and ResNet), YoloV2/YoloV3/YoloV2-tiny/YoloV3-tiny and FasterRCNN-like object detection models. |
| [gvaclassify](gvaclassify) | Performs object classification. Accepts the ROI as an input and outputs classification results with the ROI metadata. |
| [gvainference](gvainference) | Runs deep learning inference using any model with an RGB or BGR input. |
| [gvaaudiodetect](gvaaudiodetect) | Performs audio event detection using AclNet model. |
| [gvatrack](gvatrack) | Performs object tracking using zero-term or short-term tracking algorithms. Zero-term tracking assigns unique object IDs and requires object detection to run on every frame. Short-term tracking allows to track objects between frames, thereby reducing the need to run object detection on each frame. |
| [gvametaaggregate](gvametaaggregate) | Aggregates inference results from multiple pipeline branches. |
| [gvametaconvert](gvametaconvert) | Converts the metadata structure to the JSON format. |
| [gvametapublish](gvametapublish) | Publishes the JSON metadata to MQTT or Kafka message brokers or files. |
| [gvapython](gvapython) | Provides a callback to execute user-defined Python functions on every frame. Can be used for metadata conversion, inference post-processing, and other tasks. |
| [gvawatermark](gvawatermark) | Overlays the metadata on the video frame to visualize the inference results. |
| [gvafpscounter](gvafpscounter) | Measures frames per second across multiple streams in a single process. |
