## Build docker image containing GVA plugins and dependencies

```
git clone https://github.com/opencv/gst-video-analytics.git
cd gstreamer-plugins/docker
./build_docker_image.sh
```

You can go and take a cup of coffee while it is being built. Above command will build docker image named `gstreamer-plugins:latest`.
 You will be able to run this via instructions below.

## Acquire datasets, models and more
Now, after you acquired `gstreamer-plugins` image, you are ready to run container. But before doing such, you should do some pre-actions to be able to mount video files, models, etc. to container:

1.  Create temporary folder somewhere you would like to work (e.g. `~`) and a few more for models and datasets:
   ```sh
   mkdir ~/gstva
   mkdir ~/gstva/models
   mkdir ~/gstva/models/intel
   mkdir ~/gstva/models/common
   mkdir ~/gstva/video
   ```

2. Prepare ready-for-use models in IR (Intermediate Representation, .xml + .bin) format. You can do it many ways. The most simple ones:
 * Download and install [OpenVINO](https://software.intel.com/en-us/openvino-toolkit). After installing you will find models in `/opt/intel/computer_vision_sdk/deployment_tools/intel_models`
 * Convert arbitrary model to IR format with [Model Optimizer](https://software.intel.com/en-us/articles/OpenVINO-ModelOptimizer)

   When you have models prepared (from one or multiple sources), copy them to our working directory for convenience:
   ```sh
   # uncomment one or more below depending on how you got models
   # cp -r /opt/intel/computer_vision_sdk/deployment_tools/intel_models/* ~/gstva/models/intel/
   # cp -r ~/open_model_zoo/intel_models/* ~/gstva/models/intel/
   # cp -r <path/to/your/IR/models/folder>/* ~/gstva/models/common/
   ```

3. Prepare videos.

   Download any .h264/.mp4 videos. Copy them to our working directory for convenience:
   ```sh
   # uncomment below and use with appropriate videos path
   # cp <path/to/your/videos/folder>/* ~/gstva/video
   ```

## Run docker container
Now you're all set and ready to run container. You can do it two ways:
 * [With plain `docker run` command](https://github.com/opencv/gst-video-analytics/wiki/Docker-Run)
 * [With user-friendly shell script that hides details of `docker run`](https://github.com/opencv/gst-video-analytics/wiki/Docker-Run-Script)