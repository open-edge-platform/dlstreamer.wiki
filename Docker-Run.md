## Run container
1. Our image is very difficult system and to work properly you need to let it use your X server, but image would like to have full access if you understand me

```sh
xhost local:root
```

2. This is the end (like the song from Skyfall movie, you know agent 007 and so on). You need the below command to run docker container. But it need access to following:

*  datasets
*  models
*  GPU
*  mapping to host network (to access X server)

In the command below you will find some variables you need to replace by path to the datasets and models it is the way you provide access to them and `--privileged` with `--net=host` for the GPU access and host network access and for correct interaction with X server it requires to be mapped `~/Xauthority` and `/tmp/.X11-unix`.

The template of the command to run container is:

```sh
docker run -it --privileged --net=host \
\
-v ~/.Xauthority:/root/.Xauthority \
-v /tmp/.X11-unix:/tmp/.X11-unix \
-e DISPLAY=$DISPLAY \
\
-v <intel_models_path>:/root/intel_models:ro \
-v <common_models_path>:/root/common_models:ro \
-e MODELS_PATH=/root/intel_models:/root/common_models \
\
-v <image_datasets_path>:/datasets:ro \
-v <video_datasets_path>:/root/video-examples:ro \
-e VIDEO_EXAMPLES_DIR=/root/video-examples \
\
gstreamer-plugins:latest
bash
```

For those who won't get the idea you should do these changes:

> For this how-to we are working under home directory as you remember 

*  *<intel_models_path>* -> `~/gstva/models/intel`
*  *<common_models_path>* -> `~/gstva/models/common`
*  *<image_datasets_path>* -> `~/gstva/datasets/images`
*  *<video_datasets_path>* -> `~/gstva/datasets/videos`


And the final command for our how-to is:

```sh
docker run -it --privileged --net=host \
\
-v ~/.Xauthority:/root/.Xauthority \
-v /tmp/.X11-unix:/tmp/.X11-unix \
-e DISPLAY=$DISPLAY \
\
-v ~/gstva/models/intel:/root/intel_models:ro \
-v ~/gstva/models/common:/root/common_models:ro \
-e MODELS_PATH=/root/intel_models:/root/common_models \
\
-v ~/gstva/datasets/images:/datasets:ro \
-v ~/gstva/datasets/videos:/root/video-examples:ro \
-e VIDEO_EXAMPLES_DIR=/root/video-examples \
\
gstreamer-plugins:latest
bash
```

## Run samples
Now you're able to [run samples](Build-and-Run#run-samples)