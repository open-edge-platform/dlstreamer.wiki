# Building OpenVINO
1. Clone https://github.intel.com/OpenVINO/dldt
2. Go to inference-engine folder and follow instructions to build it.

Below you can see example where of setupvars script for scenario when you cloned OpenVINO into /opt/work/openvino/dldt
Also in the GST_PLUGIN_PATH we set path to gstreamer-plugins built from repository gstreamer-plugins

```shell
export INFERENCEENGINE_PATH=/opt/work/openvino/dldt/inference-engine
export VIDEOS_PATH=/opt/work/openvino/video-examples
export MODELS_PATH=/opt/work/openvino/intel_models

export MKL_DNN_TEMP_PATH=$INFERENCEENGINE_PATH/temp/mkltiny_lnx_20180510/lib
export GST_PLUGIN_PATH=/opt/work/gstreamer/gstreamer-plugins/build/intel64/Release/lib

export LD_LIBRARY_PATH="$GST_PLUGIN_PATH:$INFERENCEENGINE_PATH/bin/intel64/Release/lib"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$MKL_DNN_TEMP_PATH"
export InferenceEngine_DIR=$INFERENCEENGINE_PATH/share

```
