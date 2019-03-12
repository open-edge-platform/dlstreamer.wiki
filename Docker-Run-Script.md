You can run container `gstreamer-plugins` via shell script. The script [`run_gstreamer_plugin_container.sh`](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins/blob/master/docker/run_gstreamer_plugin_container.sh) can be found in `docker` folder of 'gstreamer-plugins` [repository](https://gitlab.devtools.intel.com/video-analytics/gstreamer-plugins).

Once you've got the script, you can see its interface. Run:
```sh
./run_gstreamer_plugin_container.sh -h
```
Example of output:
```
usage: sudo ./run_gstreamer_plugin_container.sh [--video-examples-path=<path>]
[--intel-models-path=<path>] [--models-path=<path>] [--ctest-results-path=<path>]
[--image-name=<name>]
```
Example of usage aligned with previous steps of downloading models, video-examples, etc.:
```sh
sudo ./run_gstreamer_plugin_container.sh --video-examples-path=~/gstva/datasets/videos --intel-models-path=~/gstva/models/intel --models-path=~/gstva/models/common --image-name=gstreamer-plugins:latest
```