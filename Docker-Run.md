## Run container

### Configure X server access
Some samples from GStreamer Video Analytics image use GUI, that is why access to X server is needed. In order to allow connection to the host's system X server from docker container - issue following command to modify access list for your X server.

```sh
xhost local:root
```

### Docker run parameters
GStreamer Video Analytics docker container requires following to be fully operational
*  datasets
*  models  
In the command below you will find some variables you need to replace by path to the datasets and models. 
*  GPU  
Option `--privileged` required to allow docker container access host system's GPU. 
*  mapping to host network (to access X server)  
Option `--net=host` provides to container host network access needed for correct interaction with X server.
* Files `~/Xauthority` and `/tmp/.X11-unix` mapped to the container are needed to ensure smooth authentication with X server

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
-v <video_datasets_path>:/root/video-examples:ro \
-e VIDEO_EXAMPLES_DIR=/root/video-examples \
\
gstreamer-plugins:latest
```

> If you are working under home directory, example below demonstrates how to run container

*  *<intel_models_path>* -> `~/gstva/models/intel`
*  *<common_models_path>* -> `~/gstva/models/common`
*  *<video_datasets_path>* -> `~/gstva/video`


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
-v ~/gstva/video:/root/video-examples:ro \
-e VIDEO_EXAMPLES_DIR=/root/video-examples \
\
gstreamer-plugins:latest
```

## Run samples
Now you're able to [run samples](Build-and-Run#run-samples)