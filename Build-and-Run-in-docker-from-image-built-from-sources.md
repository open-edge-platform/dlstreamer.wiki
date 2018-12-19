## Build docker image containing GVA plugins and dependencies

* Download archive of [OpenVINO 2018 R4][openvino_link]
* Download `MediaStack.tar.gz` archive of [MediaStack][media_stack_link]
* Copy both archives from previous steps into `docker/OpenVINO` folder within current repository
* Run from root folder of current repository the following command:

    ```sh
    ./docker/build_image_chains.sh
    ```

You can go and take a cup of coffee while it is being built. Above command will build docker image named `gstreamer-plugin:demo`.
 You will be able to run this via instructions below.

## Run docker container

* Download video-examples and image datasets with the following commands:

    ```sh
    git clone https://github.intel.com/video-analytics/video-examples /tmp/video-examples
    ```

* Allow xhost connection to local family by root with following command:

    ```sh
    xhost local:root
    ```

* Run docker container from root of repository by running next script:

    ```sh
    ./docker/run_image_chain.sh
    ```

## Run samples within docker container
After running above command you will appear inside of container in interactive `/bin/bash` session in folder with shell samples. You will be able to run samples from current folder.

For example:

    ```sh
    ./demo_vehicle_detection_2sources_cpu.sh
    ```

[openvino_link]: https://software.intel.com/en-us/openvino-toolkit/choose-download/free-download-linux
[media_stack_link]: https://github.com/Intel-Media-SDK/MediaSDK/releases/tag/MediaSDK-2018-Q2.2
