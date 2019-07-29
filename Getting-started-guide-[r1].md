**Read the instructions carefully!**

**Do not neglect any of the items to work correctly!**

## Get GVA plugins and samples
The fastest way to try GVA plugins and samples is to get it in pre-built docker image (go through instructions [there](Acquire-docker-image-and-run-docker-container) and choose appropriate option). In this case you don't need to build anything. If this way doesn't suit you for any reason, you have to build GVA plugins and samples by yourself. Choose where do you want to do such:
* [in docker container](Acquire-docker-image-and-run-docker-container) (what is docker container - [link](https://www.docker.com/resources/what-container));
* [physically on your host machine](Build-on-host-machine).

## Run samples
Let's jump to shell samples folder if you're not in it already.
```sh
cd gstreamer-plugins/samples/shell
```

Full list of samples with descriptions can be found [here](https://github.intel.com/video-analytics/gstreamer-plugins/blob/master/samples/shell/Readme.md). This instruction is quite extensive, so if you just want a  quick and easy dive-in, you do following:
```
./face_detection_and_classification.sh
```
**Note:** Before running samples make sure you have sourced OpenVINO environment variables (if you chose to build and run in docker, it will be already sourced when the container starts):
```
source /opt/intel/computer_vision_sdk/bin/setupvars.sh
```
During sample run you should see a video with object detection and attributes recognition (boxes around faces are drawn on video frames along with recognized attributes)

Learn from samples sources how GVA plugins should be used. 