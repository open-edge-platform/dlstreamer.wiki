## Prerequisites on host system
* Add nnlsdpdocker-repo.inn.intel.com to docker [insecure-registries](https://docs.docker.com/registry/insecure/)
  
  *  Edit the `daemon.json` file, whose default location is
      `/etc/docker/daemon.json` on Linux.
  
      If the `daemon.json` file does not exist, create it. Assuming there are no
      other settings in the file, it should have the following contents:
  
      ```json
      {
        "insecure-registries" : ["nnlsdpdocker-repo.inn.intel.com"]
      }
      ```  
  
  * Restart Docker for the changes to take effect by these commands:
      ```sh
      sudo systemctl daemon-reload
      sudo systemctl restart docker
      ```

  
  Repeat these steps on every Engine host that wants to access your registry.




  * If nnlsdpdocker-repo.inn.intel.com host is unreachable from  your network, you need to build docker image manually from this repo sources. For that please use another way to acquire docker image - [build it from this repo sources](Build-docker-image-from-sources-and-run-docker-container)

  * Pull image from registry
      ```sh
      docker login nnlsdpdocker-repo.inn.intel.com
      docker pull nnlsdpdocker-repo.inn.intel.com/va/gstreamer-plugins:latest
      docker tag nnlsdpdocker-repo.inn.intel.com/va/gstreamer-plugins:latest gstreamer-plugins:latest
      ```

## Run docker container
Next steps are to prepare models, datasets, etc. and then run container. See instructions [here](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/wikis/Container-Prerequisites) 