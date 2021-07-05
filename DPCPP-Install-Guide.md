There is an opportunity to improve E2E DLStreamer pipeline performance by executing overlay (`gvawatermark`) and tracking (`gvatrack`) operations on GPU, if pipeline relies on GPU-backed memory (such as `VASurface` or `DMABuf`, which can be produced by gst-vaapi elements).
For that, installation of Intel® oneAPI DPC++/C++ Compiler is required.
> **NOTE**: Installation of Intel® oneAPI DPC++/C++ Compiler is preview quality feature, so it can impact performance or/and stability of OpenVINO™ inference on GPU devices. 
> 
> Besides installing Intel® oneAPI DPC++/C++ Compiler, the script updates OpenCL driver stack to version 21.19.19792 required by DPC++. Such update may potentially cause some degradation of GPU inference performance, especially on platforms with Intel® Core™ processor 9th generation and older. Hence, to proceed on these platforms script requires flag --upgrade_driver, which forces OpenCL driver update to version 21.19.19792. On newer hardware (10th and 11th generation) OpenCL driver will be upgraded implicitly, but still may potentially impact GPU inference performance.
Note, that if you see any functional/performance regressions you can always re-run that script with --uninstall_driver flag to remove OpenCL driver and then run install_NEO_OCL_driver.sh script from OpenVINO install directory to restore original OpenCL driver.

> **Known issues**:
> 1. DL Streamer from OpenVINO™ Toolkit 2021.4 can't execute tracking on GPU out of the box. Pipelines with gvatrack throw an error on startup if video memory is used.
> 
>    Workaround is to replace the library for tracking on GPU (/opt/intel/openvino_2021/data_processing/dl_streamer/lib/libvasot_gpu.so.1.7.0) with a new one from the archive 
>    
>    wget https://downloadmirror.intel.com/30538/eng/vasot.2021.4.ubuntu18.dpcpp.opencv.4.5.3.tar.xz
>    
> 2. Pipelines that contains the both gvatrack and gvawatermark elements working on GPU throw an error if any "queue" element is placed between them.
> 
>    For example: decodebin ! gvadetect ! queue ! **gvatrack device=GPU** ! **queue** ! gvaclassify ! ... ! queue ! **gvawatermark device=GPU** ! ...
>    
>    Workaround is to remove all "queue" elements between gvatrack and gvawatermark elements from a pipeline. Another way is to use CPU based tracker if  GPU based overlay is going to be used in pipeline. 
>    
>    For example: decodebin ! gvadetect ! queue ! gvatrack device=**CPU** ! queue ! gvaclassify ! ... ! queue ! gvawatermark device=**GPU** ! ...



### Step 1: Download Intel® oneAPI DPC++/C++ Compiler installation script
   ```sh
   wget https://raw.githubusercontent.com/openvinotoolkit/dlstreamer_gst/master/scripts/install_dpcpp_dependencies.sh && chmod +x install_dpcpp_dependencies.sh
   ```

### Step 2: Run the following commands to install Intel® oneAPI DPC++/C++ Compiler and enable its development environment:
   ```sh
   sudo -E ./install_dpcpp_dependencies.sh --type <type>
   source /opt/intel/oneapi/compiler/2021.2.0/env/vars.sh
   ```

Available values for `--type` parameter are `devel`, `runtime`. Choice depends on how exactly you installed/installing DLStreamer. Generally, if you are building DLStreamer from sources, you should choose `devel`. If you are downloading pre-built DLStreamer binaries, you should choose `runtime`. For detailed instructions please see [Install Guide](https://github.com/openvinotoolkit/dlstreamer_gst/wiki/Install-Guide)

> **NOTE**: If your OS is Ubuntu 18.04, you should also do:
   ```sh
   unset OCL_ICD_FILENAMES
   ```
