## Get GVA plugins and samples

There are two ways to use samples:

- [in docker container](Acquire-docker-image-and-run-docker-container) (what is docker container - [link](https://www.docker.com/resources/what-container));
- [physically on your host machine](Build-on-host-machine).

## Run samples

Let's jump to shell samples folder if you're not in it already.

```sh
cd ~/gst-video-analytics/samples/shell
```

Full list of samples with descriptions can be found [here](../blob/master/samples/shell/Readme.md). This instruction is quite extensive, so if you just want a quick and easy dive-in, you do following:

```sh
./face_detection_and_classification.sh <path_to_video_file>
```

**Note:** Before running samples make sure you have sourced OpenVINO environment variables (if you chose to build and run in docker, it will be already sourced when the container starts):

```sh
source /opt/intel/computer_vision_sdk/bin/setupvars.sh
```

During sample run you should see a video with object detection and attributes recognition (boxes around faces are drawn on video frames along with recognized attributes)

Learn from samples sources how GVA plugins should be used.
