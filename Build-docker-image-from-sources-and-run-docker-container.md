## Build docker image containing GVA plugins and dependencies

```
git clone https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins.git
cd gstreamer-plugins/docker
./build_gstreamer_plugin_image.sh
```

You can go and take a cup of coffee while it is being built. Above command will build docker image named `gstreamer-plugins:latest`.
 You will be able to run this via instructions below.

## Run docker container
Next steps are to prepare models, datasets, etc. and then run container. See instructions [here](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/wikis/Container-Prerequisites) 