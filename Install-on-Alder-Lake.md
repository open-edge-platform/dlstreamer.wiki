To install `DL Streamer` on 12th Gen Intel® Core™ processor (formerly Alder Lake), first, follow general [Install Guide](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/Install-Guide). This will provide full support for CPU only pipelines on Alder Lake.  
To employ hardware acceleration for media (by means of gst-vaapi plugin and DLStreamer vaapi-based pre-processing) and offload pipelines to GPU, additional steps required.

# Ubuntu 20.04

Run script `/opt/intel/openvino/install_dependencies/install_NEO_OCL_driver.sh` to update both OpenCL and media drivers from Intel APT repository. After script execution completed, run these commands to use new media driver and check installation success:
```sh
export LIBVA_DRIVERS_PATH=/usr/lib/x86_64-linux-gnu/dri:${LIBVA_DRIVERS_PATH}
vainfo
```
If reported media driver version is 21.2.2, then installation was successful. If it's not, please download and install Debian package with media driver 21.2.2 manually by running the following commands:
```sh
wget https://repositories.intel.com/graphics/ubuntu/pool/main/i/intel-media-driver-non-free/intel-media-va-driver-non-free_21.2.2+i593~u20.04_amd64.deb
sudo dpkg -i intel-media-va-driver-non-free_21.2.2+i593~u20.04_amd64.deb
rm intel-media-va-driver-non-free_21.2.2+i593~u20.04_amd64.deb
```

You can run `vainfo` again to make sure media driver 21.2.2 is installed and used

# Ubuntu 18.04

Hardware acceleration for media is not supported

# CentOS 7

Hardware acceleration for media is not supported
