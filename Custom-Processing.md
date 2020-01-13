The DL model inference in general takes abstract tensors on input and output.
The tensor is abstract N-dimension array and stored in GStreamer metadata using flexible key-value container GstStructure,
with helper C++ class GVA::Tensor defined and implemented in [this header file](blob/master/gst-libs/gst/videoanalytics/gva_roi_meta.h#L59)

# 1. A