* What additional capabilities need to be implemented in lower layers (Inference Engine, MKL-DNN, clDNN, Media SDK, etc.) to improve performance further?
* Can GStreamer / FFMPEG  support batching: multiple per-source instances of inference plugin internally combine frames into batches and run single inference?
* HDDL2 architecture: offloading multiple Gstreamer elements (subgraph) to HDDL2 with data control managed by ARM
    - override the gstreamer scheduling for the subgraph, which would allow to virtualize the elements
   VS
    - expose HDDL2 to host as VAAPI, OpenCL and OpenVINO device with per-frame control from host but data itself staying in HDDL2 memory
* Granularity, thin vs fat Plugins: single model inference per plugin vs multiple/all models in single plugin
* Can we support Dynamic Load Balancing between IP Blocks (Example CPU + GPU)?
* Can we support Auto Tuning of Pipeline Parameters (Batch size, Configuration Parameters)
* How do we address emerging Security Concerns? (secure streams, secure inferences, secure + media inference pipeline)
