Object classification (requires GstVideoRegionOfInterestMeta on input)

```sh
Pad Templates:
  SINK template: 'sink'
    Availability: Always
    Capabilities:
      video/x-raw
                 format: { (string)BGRx, (string)BGRA, (string)BGR, (string)NV12, (string)I420 }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]
  
  SRC template: 'src'
    Availability: Always
    Capabilities:
      video/x-raw
                 format: { (string)BGRx, (string)BGRA, (string)BGR, (string)NV12, (string)I420 }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]

Element has no clocking capabilities.
Element has no URI handling capabilities.

Pads:
  SINK: 'sink'
    Pad Template: 'sink'
  SRC: 'src'
    Pad Template: 'src'

Element Properties:
  adaptive-skip          : (experimental) skip inference execution if all 
                           inference resources are busy
                           flags: readable, writable
                           Boolean. Default: false
  allocator-name         : Registered allocator name to be used
                           flags: readable, writable
                           String. Default: null
  batch-size             : Number frames for batching. Note: There are several 
                           limitations and it`s not recommended to use it. 
                           Before use it make sure that all network layers have 
                           batch in the first dimension, otherwise it works 
                           incorrectly.
                           flags: readable, writable
                           Unsigned Integer. Range: 1 - 1024 Default: 1 
  cpu-streams            : Use multiple inference streams/instances for better 
                           parallelization and affinity on CPU. Default mode is 
                           auto
                           flags: readable, writable
                           Unsigned Integer. Range: 0 - 4294967295 Default: 0 
  device                 : Type of device for inference (CPU or GPU)
                           flags: readable, writable
                           String. Default: "CPU"
  every-nth-frame        : Run inference for every Nth frame. Other frames will 
                           just bypass this element.
                           flags: readable, writable
                           Unsigned Integer. Range: 1 - 4294967295 Default: 1 
  extension              : Comma separated list of KEY=VALUE where KEY is 
                           device name and VALUE is extension path.
                           flags: readable, writable
                           String. Default: ""
  gpu-streams            : Use multiple inference streams/instances for better 
                           parallelization and affinity on GPU. Default mode is 
                           auto
                           flags: readable, writable
                           Unsigned Integer. Range: 0 - 4294967295 Default: 0 
  height                 : Height to which the network will be reshape.
                           flags: readable, writable
                           Unsigned Integer. Range: 0 - 4294967295 Default: 0 
  infer-config           : Comma separated list of KEY=VALUE parameters for 
                           Inference Engine configuration
                           flags: readable, writable
                           String. Default: ""
  inference-id           : Id for the inference engine to be shared between 
                           plugin instances
                           flags: readable, writable
                           String. Default: null
  model                  : Inference model file path
                           flags: readable, writable
                           String. Default: null
  model-proc             : JSON file with description of input/output layers 
                           pre-processing/post-processing
                           flags: readable, writable
                           String. Default: null
  name                   : The name of the object
                           flags: readable, writable
                           String. Default: "gvaclassify0"
  nireq                  : number of inference requests
                           flags: readable, writable
                           Unsigned Integer. Range: 0 - 1024 Default: 0 
  object-class           : Object class
                           flags: readable, writable
                           String. Default: ""
  parent                 : The parent of the object
                           flags: readable, writable
                           Object of type "GstObject"
  pre-proc               : Select a pre-processing method (color conversion and 
                           resize), one of 'ie', 'opencv', 'g-api', 'vaapi'
                           flags: readable, writable
                           String. Default: "ie"
  qos                    : Handle Quality-of-Service events
                           flags: readable, writable
                           Boolean. Default: false
  reshape                : Enabling network reshaping. Use only 'reshape=true' 
                           without width and height properties if you want to 
                           reshape network to the original size of input frames. 
                           Note: this feature have a set of limitations. Before 
                           use, make sure that your network supports reshape
                           flags: readable, writable
                           Boolean. Default: false
  skip-classified-objects: Allows to skip cassification on frames series. 
                           Classification results on skipped frames are 
                           propagated from last classified frame to subsequent 
                           ones, the number of which is set by skip-interval 
                           property.
                           flags: readable, writable
                           Boolean. Default: false
  skip-interval          : Sets the number of frames on which classification 
                           will be skipped   
                           flags: readable, writable
                           Unsigned Integer. Range: 0 - 4294967295 Default: 0 
  width                  : Width to which the network will be reshape.
                           flags: readable, writable
                           Unsigned Integer. Range: 0 - 4294967295 Default: 0 

```
