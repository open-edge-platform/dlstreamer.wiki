# Gstreamer Plugins

## Overview
This repo contains a collection of GStreamer plugins (GVA plugins, Gstreamer Video Analytics plugins) to enable video analytics pipelines on Intel hardware. You can build gstreamer pipelines with these plugins to acquire:
* Hardware video decode and encode (currently with [VAAPI plugins](https://github.com/GStreamer/gstreamer-vaapi) usage)
* DL inference based on [Intel OpenVINO](https://software.intel.com/en-us/openvino-toolkit) inference engine, e.g. object detection and object recognition
* Visualizing recognized objects (bounding boxes and labels) on video frames

## Prerequisites
### Hardware
* Refer to OpenVINO SDK for [inference plugin requirements](https://software.intel.com/en-us/openvino-toolkit/hardware);
* Refer to gstreamer-vaapi for [HW accelerated video decode and encode requirements](https://github.com/GStreamer/gstreamer-vaapi).
### Software
* Linux* system with kernel >= 4.15 fully supported;
* Windows* system supported only via [docker container] (Not validated, experimental support).

## Build and Run
You can find extensive and detailed instructions on how you build plugins and run samples in [docker container] and on host machine [here](https://github.intel.com/video-analytics/gstreamer-plugins/wiki/Build-and-Run)

[docker container]: https://www.docker.com/resources/what-container
