## Prerequisites on host system
Your system should have installed docker client in order to pull docker images.  
Docker images are hosted on secured Harbor* docker repository https://nnlsdpdocker-repo.inn.intel.com which is visible to Intel Internal network. Server have secured certificate valid in the Intel network. 

## Pulling image from registry
      ```sh
      docker login nnlsdpdocker-repo.inn.intel.com
      docker pull nnlsdpdocker-repo.inn.intel.com/va/gstreamer-plugins:latest
      docker tag nnlsdpdocker-repo.inn.intel.com/va/gstreamer-plugins:latest gstreamer-plugins:latest
      ```
> Login to the registry can be performed using your IDSID and password.

If you observe following error:

```
Error response from daemon: Get https://nnlsdpdocker-repo.inn.intel.com/v2/: x509: certificate signed by unknown authority
```

This means that Intel Root CA are not installed on your machine. From this point you have **two** options described below:

### (Option 1) Adding Harbor* registry to insecure registries (Simple, but NOT reccomended)
If for some reasons you don't want to install Intel Root CA on your system, you still have option to use internal docker registry by adding nnlsdpdocker-repo.inn.intel.com to docker [insecure-registries](https://docs.docker.com/registry/insecure/)
  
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
      sudo service docker restart
      ```



### (Option 2) Installing Intel Root CA (Recommended)

* Check that you have Base Intel Certs on your systems:

```sh
ll /etc/ssl/certs/Intel*
```

If there are no certs follow instruction below to install it

* Download the certificate in /usr/local/share/ca-certificates

```sh
cd /usr/local/share/ca-certificates
sudo wget -O "IntelSHA2RootChain-Base64.zip" http://certificates.intel.com/repository/certificates/IntelSHA2RootChain-Base64.zip
sudo unzip IntelSHA2RootChain-Base64.zip
sudo rm IntelSHA2RootChain-Base64.zip

sudo wget -O "IntelRootChain-Base64.zip" http://certificates.intel.com/repository/certificates/Intel%20Root%20Certificate%20Chain%20Base64.zip
sudo unzip IntelRootChain-Base64.zip
sudo rm IntelRootChain-Base64.zip
```
 
* Refresh the certificate list

```sh
sudo update-ca-certificates --fresh
```
 
* Verify they are installed

```sh
ll /etc/ssl/certs/Intel*
```

* Restart docker:

```sh
sudo service docker restart
```
 
> If https://nnlsdpdocker-repo.inn.intel.com host is unreachable from  your network, you need to build docker image manually from this repo sources. For that please use another way to acquire docker image - [build it from this repo sources](Build-docker-image-from-sources-and-run-docker-container)


## Acquire datasets, models and more
Now, after you acquired `gstreamer-plugins` image, you are ready to run container. But before doing such, you should do some pre-actions to be able to mount video files, models, etc. to container:

1.  Create temporary folder somewhere you would like to work (e.g. `~`) and few more for models and datasets

   ```sh
   mkdir ~/gstva
   mkdir ~/gstva/models
   mkdir ~/gstva/models/intel
   mkdir ~/gstva/models/common
   mkdir ~/gstva/video
   mkdir ~/gstva/datasets
   ```

2. Copy from the share OpenVINO models (I like to call them `intel_models`, let's keep doing this through this how-to)
   >  slash at the end of path is required
   ```sh
   rsync -r /nfs/site/proj/sfp/sfp_automotive/va/models/openVINO/2018.5.445/ ~/gstva/models/intel
   ```

3. Copy from the share **NON**-`intel_models` (This one I like to call `common_models`, you know what we are going to do with this naming :wink:)

   ```sh
   rsync -r /nfs/site/proj/sfp/sfp_automotive/common/models/ ~/gstva/models/common
   ```

4. OK, if you are here, you definitely would like to check out this release, but it is the most difficult part of this how-to: we are going to copy OpenCV datasets into the `gstva/datasets`, but to avoid misleading let's call them `images` and put them under this name

   ```sh
   rsync -r /nfs/site/proj/sfp/sfp_automotive/va/datasets/ ~/gstva/datasets/images
   ```

5. Now, the most programmer step. We will use `git` to copy our video examples, but like a true-programmers we won't use `git-lfs`:

   ```sh
   git clone https://gitlab.devtools.intel.com/video-analytics/video-examples.git ~/gstva/video
   ```

## Run docker container
Now you're all set and ready to run container. You can do it two ways:
 * [With plain `docker run` command](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/wikis/Docker-Run)
 * [With user-friendly shell script that hides details of `docker run`](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/wikis/Docker-Run-Script)
