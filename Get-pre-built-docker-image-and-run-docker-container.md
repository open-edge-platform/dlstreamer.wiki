## Prerequisites on host system
* Add nnladtdocker-repo.inn.intel.com:5905 to docker [insecure-registries](https://docs.docker.com/registry/insecure/)
  
  *  Edit the `daemon.json` file, whose default location is
      `/etc/docker/daemon.json` on Linux.
  
      If the `daemon.json` file does not exist, create it. Assuming there are no
      other settings in the file, it should have the following contents:
  
      ```json
      {
        "insecure-registries" : ["nnladtdocker-repo.inn.intel.com:5905"]
      }
      ```  
  
  * Restart Docker for the changes to take effect by these commands:
      ```sh
      sudo systemctl daemon-reload
      sudo systemctl restart docker
      ```

  
  Repeat these steps on every Engine host that wants to access your registry.




* If nnladtdocker-repo.inn.intel.com:5905 host is unreachable from  your network, you need to build docker image manually from this repo sources. For that please use another way to acquire docker image - [build it from this repo sources](Build-docker-image-from-sources-and-run-docker-container)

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