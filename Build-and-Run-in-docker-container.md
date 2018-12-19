What is docker container - [link](https://www.docker.com/resources/what-container).

## Prerequisites on host system
* Install [Docker CE](https://docs.docker.com/install/)

## Acquire docker image and run a container
Choose one of the options below:
1. Get and play with pre-built docker image. This is the recommended way if you want to use plugins in docker container. You download pre-built docker image based on Ubuntu 16.04 with fully prepared environment and run the container.

   Instruction is [here](Build-and-Run-in-docker-from-pre-built-image)

   
2. Build an image from this repo sources by yourself. You may need this if you have problems with option 1, e.g. you can't pull image from registry.

   Instruction is [here](Build-and-Run-in-docker-from-image-built-from-sources)

## Run samples
Assuming that you have your container from previous step running and you're in samples folder, you can run one of the samples:
```shell
./demo_vehicle_detection_2sources_cpu.sh
```

