## Build docker image containing GVA plugins and dependencies

```
git clone https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins.git
cd gstreamer-plugins/docker
./build_gstreamer_plugin_image.sh
```

You can go and take a cup of coffee while it is being built. Above command will build docker image named `gstreamer-plugins:latest`.
 You will be able to run this via instructions below.

## Acquire datasets, models and more
Now, after you acquired `gstreamer-plugins` image, you are ready to run container. But before doing such, you should do some pre-actions to be able to mount video files, models, etc. to container:

1.  Create temporary folder somewhere you would like to work (e.g. `~`) and few more for models and datasets

```sh
mkdir gstva
mkdir gstva/models
mkdir gstva/datasets
```

2. Copy from the share OpenVINO models (I like to call them `intel_models`, let's keep doing this through this how-to)
>  slash at the end of path is required
```sh
rsync -r /nfs/site/proj/sfp/sfp_automotive/va/models/openVINO/2018.5.445/ gstva/models/intel
```

3. Copy from the share **NON**-`intel_models` (This one I like to call `common_models`, you know what we are going to do with this naming :wink:)

```sh
rsync -r /nfs/site/proj/sfp/sfp_automotive/common/models/ gstva/models/common
```

4. OK, if you are here, you definitely would like to check out this release, but it is the most difficult part of this how-to: we are going to copy OpenCV datasets into the `gstva/datasets`, but to avoid misleading let's call them `images` and put them under this name

```sh
rsync -r /nfs/site/proj/sfp/sfp_automotive/va/datasets/ gstva/datasets/images
```

5. Now, the most programmer step. We will use `git` to copy our video examples, but like a true-programmers we won't use `git-lfs`:

```sh
git clone https://gitlab.devtools.intel.com/video-analytics/video-examples.git gstva/datasets/videos
```

*Actually, as you have noticed author of this how-to is not native English user. So, is anyone use pluralism for video word like video`s`?*

## Run docker container
Now you're all set and ready to run container. You can do it two ways:
 * [With plain `docker run` command](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/wikis/Docker-Run)
 * [With user-friendly shell script that hides details of `docker run`](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/wikis/Docker-Run-Script)