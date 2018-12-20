## Prerequisites on host system
* Add nnladtdocker-repo.inn.intel.com:5905 to docker insecure-registries, setup proxy and dns
* If nnladtdocker-repo.inn.intel.com:5905 host is unreachable from  your network, you need to build docker image manually from this repo sources. For that please get back to [this](Build-and-Run-in-docker-container) instruction and choose another way to acquire docker image - [build it from this repo sources](Build-and-Run-in-docker-from-image-built-from-sources)

## Run docker container
* Configure xhost for X forwarding:
   ```shell
   xhost local:root
   ```
* Prepare video examples:
   ```shell
   git clone https://github.intel.com/video-analytics/video-examples
   export VIDEO_EXAMPLES_PATH=$PWD/video-examples
   ```
* Run container and start interactive bash session inside:
   ```shell
   docker run -it --network=host -e DISPLAY=$DISPLAY -v /tmp/.X11-unix/:/tmp/.X11-unix/ -v  $VIDEO_EXAMPLES_PATH:/root/video-examples --privileged nnladtdocker-repo.inn.intel.com:5905/video-analytics/gstreamer-plugins-u16-ihd
   ```

## Run samples
Now you're able to [run samples](Build-and-Run#run-samples)