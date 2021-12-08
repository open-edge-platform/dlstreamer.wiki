Currently you can build `DL Streamer` (GStreamer Video Analytics Plugin) from the source code provided in this repository using branch [preview/support-for-windows](https://github.com/openvinotoolkit/dlstreamer_gst/tree/preview/support-for-windows), either building it on host system, or as a Docker image.

# Option 1: Compile DL Streamer from sources on host system

> **NOTE**: These instructions are verified on Windows 10 Version 1909

### Step 1: Clone this repository
First, clone this repository into folder `%USERPROFILE%\intel\dlstreamer_gst` and checkout branch:
```bat
md %USERPROFILE%\intel
git clone -b preview/support-for-windows https://github.com/openvinotoolkit/dlstreamer_gst.git %USERPROFILE%\intel\dlstreamer_gst
cd %USERPROFILE%\intel\dlstreamer_gst
```

### Step 2: Install dependencies
Install Python 3 for Windows:
https://www.python.org/downloads/

Install CMake 3.19 for Windows:
https://cmake.org/download/

Install Visual Studio 2019* from official site with C++ build tools:
https://visualstudio.microsoft.com/downloads/

Install pkg-config using one of the options:
* __Option 1__ Using MSYS2*
  * Download and install MSYS2 from official site: https://www.msys2.org/
  * Using MSYS2 terminal install pkg-config
    ```bash
    pacman -Syu
    pacman -Su
    pacman -S mingw-w64-x86_64-pkg-config
    ```
  * Close MSYS2 terminal and open Command Prompt
  * Add path to pkg-config into `PATH` env variable
    ```bat
    set PATH=%PATH%;C:\msys64\mingw64\bin
    ```
* __Option 2__ Downloading binaries
  * Download the following archives and extract them into the same folder (e.g. `%USERPROFILE%\pkg-config`):
    * https://download.gnome.org/binaries/win32/dependencies/pkg-config_0.26-1_win32.zip
    * https://download.gnome.org/binaries/win32/dependencies/gettext-runtime_0.18.1.1-2_win32.zip
    * https://ftp.acc.umu.se/pub/GNOME/binaries/win32/glib/2.28/glib_2.28.8-1_win32.zip
  * Add path to `bin` folder into `PATH` env variable
    ```bat
    set PATH=%PATH%;%USERPROFILE%\pkg-config\bin
    ```

Install GStreamer 1.16.2 runtime and development packages:
* https://gstreamer.freedesktop.org/data/pkg/windows/1.16.2/gstreamer-1.0-msvc-x86_64-1.16.2.msi
* https://gstreamer.freedesktop.org/data/pkg/windows/1.16.2/gstreamer-1.0-devel-msvc-x86_64-1.16.2.msi

> **NOTE**: if you want to use web camera as a video source then mark '_Gstreamer 1.0 plugins for capture_' for installation

Setup environment variables for GStreamer:
```bat
set PATH=%PATH%;C:\gstreamer\1.0\x86_64\bin
set PKG_CONFIG_PATH=%PKG_CONFIG_PATH%;C:\gstreamer\1.0\x86_64\lib\pkgconfig
```

### Step 3: Download and install Intel® Distribution of OpenVINO<sup>&#8482;</sup> Toolkit
Please register to download the latest version of [OpenVINO™ Toolkit for Windows*](https://software.seek.intel.com/openvino-toolkit).

For the installation recommended to follow the [OpenVINO™ Toolkit Installation Guide](https://docs.openvinotoolkit.org/latest/openvino_docs_install_guides_installing_openvino_windows.html).

After successful OpenVINO™ Toolkit package installation, run the following commands to install OpenVINO™ Toolkit dependencies and enable OpenVINO™ Toolkit development environment:
```bat
@REM Install Model Optimizer prerequisites
cd C:\Program Files (x86)\Intel\openvino_2021\deployment_tools\model_optimizer\install_prerequisites
.\install_prerequisites.bat

@REM Install Open Model Zoo downloader requirements
pip3 install -r C:\Program Files (x86)\Intel\openvino_2021\deployment_tools\open_model_zoo\tools\downloader\requirements.in

@REM Setup environment
C:\Program Files (x86)\Intel\openvino_2021\bin\setupvars.bat
```

### Step 4: Build DL Streamer
With all dependencies installed, proceed to build DL Streamer:

```bat
@REM OpenVINO™ Toolkit environment
C:\Program Files (x86)\Intel\openvino_2021\bin\setupvars.bat

@REM cmake
md %USERPROFILE%\intel\dlstreamer_gst\build
cd %USERPROFILE%\intel\dlstreamer_gst\build
cmake ..

@REM build
cmake --build . --config Release

@REM Setup env variables with script
%USERPROFILE%\intel\dlstreamer_gst\win_scripts\setup_env.bat
```

DL Streamer is now ready to use!

You can find samples in folder `%USERPROFILE%\intel\dlstreamer_gst\win_samples`. Before using the samples, run the script `download_models.bat` (located in `win_samples` folder) to download the models required for samples.

> **NOTE**: The environment variables are removed when you close the command line. As an option, you can set them in system 'Environment Variables' settings.

# Option 2: Compile DL Streamer as Docker image

### Step 1: Install Docker Desktop (if not installed)
Refer to [Docker installation documentation](https://docs.docker.com/install/)

### Step 2: Clone this repository
Clone this repository into folder `%USERPROFILE%\intel\dlstreamer_gst` and checkout branch:.
```bat
md %USERPROFILE%\intel
git clone -b preview/windows-support https://github.com/openvinotoolkit/dlstreamer_gst.git %USERPROFILE%\intel\dlstreamer_gst
cd %USERPROFILE%\intel\dlstreamer_gst
```

### Step 3: Build Docker image
Run the following command to build Docker image (you will need to get a downloadable link to the needed [OpenVINO™ Toolkit package for Windows*](https://software.seek.intel.com/openvino-toolkit)):
```bat
cd %USERPROFILE%\intel\dlstreamer_gst\docker\Windows
@REM provide a link to the OpenVINO™ Toolkit package as a first argument
@REM provide a specific image tag (by default latest)
@REM if you want to use a specific Windows image then provide its full name (by default mcr.microsoft.com/windows/servercore/iis)
build_docker_image.bat <link> [tag] [base image]
```

The build process may take significant time and should finally create Docker image `dl_streamer:<tag>` (by default `latest`).
Validate Docker image with command:
```bat
docker images | findstr dl_streamer
```
This command will return a line with image `dl_streamer:<tag>` description.
If the image is absent in your output, please repeat all the steps above.

### Step 4: Run Docker image
Run container:
```bat
docker run -it ^
-v %USERPROFILE%\intel\dl_streamer\models:C:\intel\dl_streamer\models ^
-e MODELS_PATH=C:\intel\dl_streamer\models ^
dl_streamer:<tag>
```
Here is the additional information and the meaning of some options in the docker run command:
* `-v` instances are needed to map host system directories inside Docker container.
* `-e` instances set Docker container environment variables. Samples need some of them set correctly to operate.
* Volume provided for `models` folder will be used to download and store the models. Environment variable MODELS_PATH is responsible for it.

Container will start with development environment for Visual Studio* and OpenVINO™ Toolkit and open PowerShell* in `win_samples` folder.

# Limitations
* `gvatrack` and `gvapython` elements are not available
* `gvametapublish` works only with filesystem and console output
* Docker image contains only basic GStreamer plugins. Use `gst-inspect-1.0` command for a full list of availabe plugins.
* Refer to [OpenVINO™ Toolkit for Windows*](https://docs.openvinotoolkit.org/latest/openvino_docs_install_guides_installing_openvino_docker_windows.html) for requirements to run inference on GPU in Docker

# Next Steps

[DL Streamer Tutorial](DL%20Streamer%20Tutorial)

[Samples overview](../blob/master/samples/README.md)

```
* Other names and brands may be claimed as the property of others.
```
