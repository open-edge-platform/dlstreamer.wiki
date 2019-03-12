## Build docker image containing GVA plugins and dependencies

    ```sh
    git clone https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins.git
    cd gstreamer-plugins/docker
    ./build_gstreamer_plugin_image.sh
    ```

You can go and take a cup of coffee while it is being built. Above command will build docker image named `gstreamer-plugin:latest`.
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
   After running above command you will appear inside of container in interactive `/bin/bash` session in folder with shell samples. You will be able to run samples from current folder.

## Run samples
Now you're able to [run samples](Build-and-Run#run-samples)
