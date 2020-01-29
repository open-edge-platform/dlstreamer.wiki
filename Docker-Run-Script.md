## Run container

You can run container `gst-video-analytics` via shell script. The script [`run_docker_container.sh`](../blob/master/docker/run_docker_container.sh) can be found in `docker` folder of 'gst-video-analytics' [repository](https://github.com/opencv/gst-video-analytics). Download this script to your home (~) directory.

After copying the script, you can see its interface. 
Run:
```sh
cd ~
./run_docker_container.sh -h
```

Example of output:

```sh
usage: sudo ./run_docker_container.sh [--video-examples-path=<path>]
[--intel-models-path=<path>] [--models-path=<path>] [--image-name=<name>]
```

Example of usage aligned with previous steps of downloading models, video-examples, etc.:

```sh
cd ~
sudo ./run_docker_container.sh --video-examples-path=$PWD/gstva/video --intel-models-path=$PWD/gstva/models/intel --models-path=$PWD/gstva/models/common --image-name=gst-video-analytics:latest
```

## Run samples

Now go to [Run samples](Build-and-Run#run-samples)
