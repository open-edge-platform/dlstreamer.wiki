## Build GVA plugins and samples
First, you need to build GVA plugins and samples. Choose where do you want to do such:
* [in docker container](Acquire-docker-image-and-run-docker-container) (what is docker container - [link](https://www.docker.com/resources/what-container));
* [physically on your host machine](Build-on-host-machine).

## Run samples
Assuming that you fully completed one of the paths above, you must be in samples folder.

Full list of samples with descriptions can be found [here](https://github.intel.com/video-analytics/gstreamer-plugins/blob/master/samples/shell/Readme.md). This instruction is quite extensive, so if you just want a  quick and easy dive-in, you do following:
```
./face_attributes.sh
```
During execution you should see playing a video with object detection and attributes recognition (boxes around faces are drawn on video frames along with recognized attributes)

Learn from samples sources how GVA plugins should be used.