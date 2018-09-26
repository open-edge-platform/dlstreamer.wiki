# How to run gstreamer plugins on Ubuntu 18.04

[Using built openvino binaries](Using-built-openvino-binaries)

## 1. Prerequesits

### 1.1. Pre-builded binaries

You should take all directories from here `/nfs/site/proj/sfp/sfp_automotive_users/Users/uabdumum/for-open-vino/kernel-4.16/bin` and put them to `/opt/intel/openvino`:

```shell
cp -r /nfs/site/proj/sfp/sfp_automotive_users/Users/uabdumum/for-open-vino/kernel-4.16/bin /opt/intel/openvino
```

> **Note:**
> Above folders contains binaries for kernel 4.16.
> You can find binaries for kernel 4.15 here: `/nfs/site/proj/sfp/sfp_automotive_users/Users/uabdumum/for-open-vino/bin`

### 1.2. Models

You should take all directories here `/nfs/site/proj/sfp/sfp_automotive_users/Users/uabdumum/for-open-vino/intel_models` and put them to `/opt/intel/intel_models`

```shell
cp -r /nfs/site/proj/sfp/sfp_automotive_users/Users/uabdumum/for-open-vino/intel_models/* /opt/intel/intel_models
```

### 1.3. Video examples

Clone video examples repository:

```shell
git clone https://github.intel.com/video-analytics/video-examples /opt/intel/openvino/video-examples
```

### 1.4. Dependencies

You must install some dependecies required for building/running pipelines and gstreamer plugins:

```shell
apt-get install -y libpng-dev \
    libgdk-pixbuf2.0-dev \
    libcairo2-dev \
    libpango1.0-dev \
    libglib2.0-dev \
    libgtk2.0-dev \
    libswscale-dev \
    libavcodec-dev \
    libavformat-dev \
    libusb-1.0-0-dev \
    build-essential cmake curl git \
    libopencv-dev \
    \
    libxml2-dev \
    libgstreamer1.0-0 \
    gstreamer1.0-plugins-base \
    libgstreamer1.0-dev \
    libgstreamer-plugins-base1.0-dev \
    gstreamer1.0-plugins-bad \
    gstreamer1.0-libav \
    gstreamer1.0-plugins-good \
    gstreamer1.0-plugins-ugly \
    gstreamer1.0-tools \
    gstreamer1.0-vaapi \
    i965-va-driver \
    libva-dev \
    libomp-dev \
    libopencv-dev
```

## 2. Running pipeline

### 2.1. Prerequesits

Open shell and export some environments:

```shell
export OPENVINO_PATH=/opt/intel/openvino

export GST_PLUGIN_PATH=$OPENVINO_PATH/bin/gst_plugins

export LD_LIBRARY_PATH="$GST_PLUGIN_PATH"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$OPENVINO_PATH/bin/inference_engine/lib/ubuntu_18.04/intel64"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$OPENVINO_PATH/bin/mkltiny_lnx_20180510/lib"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$OPENVINO_PATH/bin/clDNN/Release"
```
Don't leave empty entries on `LD_LIBRARY_PATH` variable.

If you would like to build some new plugin with dependencies on inference engine:

```shell
export InferenceEngine_DIR=$OPENVINO_PATH/bin/inference_engine/share
```

### 2.2. Run pipeline

```shell
gst-launch-1.0 \
    filesrc location="$OPENVINO_PATH/video-examples/pedestrians_and_cars.mp4" \
    ! decodebin ! videoconvert ! videoscale ! \
    video/x-raw,format=BGRA,width=672,height=384 \
    ! openvino-inference-st1 \
    model="$OPENVINO_PATH/intel_models/vehicle-license-plate-detection-barrier-0106/FP32/vehicle-license-plate-detection-barrier-0106.xml" \
    batch-size=1 every-nth-frame=1 device=CPU ! queue ! videoconvert ! fpsdisplaysink sync=false
```

### 2.3. Building something

Exports will look like this:

```shell
export OPENVINO_PATH=/opt/intel/openvino

export InferenceEngine_DIR=$OPENVINO_PATH/bin/inference_engine/share

export LD_LIBRARY_PATH="$OPENVINO_PATH/bin/inference_engine/lib/ubuntu_18.04/intel64"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$OPENVINO_PATH/bin/mkltiny_lnx_20180510/lib"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$OPENVINO_PATH/bin/clDNN/Release"
```

Won't forget to add your plugin path to `LD_LIBRARY_PATH` when you will run your plugins.

## 3. GPU support

Go to: https://github.com/intel/compute-runtime/releases Download deb package for latest release and run installation for file you just downloaded

```shell
sudo dpkg -i intel-opencl*.deb
```

## 4. VAAPI

gstreamer-vaapi works on Ubuntu 18.04 with iHD graphics driver out of the box. All you need to do is to set env variable

```shell
export GST_VAAPI_ALL_DRIVERS=1
```