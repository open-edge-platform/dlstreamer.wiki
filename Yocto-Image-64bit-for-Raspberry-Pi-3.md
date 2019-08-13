There is a Yocto image with video analytics gstreamer plugins for Raspberry Pi 3 with NCS(Movidius).

You can build it yourself or download prebuilt one.

## Build
There is a repository with Yocto meta layer and instructions: [meta_intel_va](https://github.intel.com/video-analytics/meta-intel-va).

## Download
Download **yocto_64_image_for_raspberrypi3.rpi-sdimg** from [Releases](https://github.intel.com/video-analytics/gstreamer-plugins/releases)

## Install
Write image on microSD card: https://www.raspberrypi.org/documentation/installation/installing-images/

## Enable plugins
After Yocto has booted you need to export env variables to make plugins available:
```shell
export GST_PLUGIN_PATH=/usr/lib/va-gstreamer-plugins
export LD_LIBRARY_PATH=$GST_PLUGIN_PATH:/opt/InferenceEngine/lib/ubuntu_16.04
```

## Samples
You can find demo samples in _/opt/va_samples_. They are gstreamer pipelines which detects objects on video files using Movidius stick for inference. Detected boxes are dumped in console output.

Run sample (e.g. face_detection.sh):
```shell
cd /opt/va_samples
bash face_detection.sh
```