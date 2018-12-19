# Build dependencies
Below you can find a set of possible ways to build plugins and run samples on host machine in following format: _OS, Gstreamer version, software/hardware support_. Choose one of these:

1. Ubuntu 16.04, Gstreamer pre-built, software decode only

   This option is one of the easiest and recommended ways to try GVA plugins on physical machine. It uses default Gstreamer version from Ubuntu repos and doesn't enable media acceleration for encode/decode operations (no gstreamer-vaapi and MediaSDK installation). Although inference can be done on GPU.
   
   Instruction is [here](Build-dependencies-Ubuntu-16.04,-Gstreamer-pre-built,-software-decode-only)

2. Ubuntu 16.04, Gstreamer latest, software & hardware decode

   This option allows you to get full GVA plugins experience on physical machine. It uses the latest Gstreamer version built from sources and iHD driver. These engage media acceleration for encode/decode operations.

   Instruction is [here](Build-dependencies-Ubuntu-16.04,-Gstreamer-latest,-software-&-hardware-decode)

3. Ubuntu 18.04, Gstreamer pre-built, software & hardware decode

   This option allows you to get full GVA plugins experience on physical machine with Ubuntu 18.04. It uses default Gstreamer version from Ubuntu repos (which is higher than the one for Ubuntu 16.04) and iHD driver. These engage media acceleration for encode/decode operations.

   Instruction is [here](Build-dependencies-Ubuntu-18.04,-Gstreamer-pre-built,-software-&-hardware-decode)