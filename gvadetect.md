Full-frame object detection (generates GstVideoRegionOfInterestMeta)

```
Pad Templates:
  SRC template: 'src'
    Availability: Always
    Capabilities:
      video/x-raw
                 format: { (string)BGRx, (string)BGRA }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]
  
  SINK template: 'sink'
    Availability: Always
    Capabilities:
      video/x-raw
                 format: { (string)BGRx, (string)BGRA }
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
  name                : The name of the object
                        flags: readable, writable
                        String. Default: "gvadetect0"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false
  model               : Inference model file path
                        flags: readable, writable
                        String. Default: null
  device              : Type of device for inference (CPU or GPU)
                        flags: readable, writable
                        String. Default: "CPU"
  batch-size          : number frames for batching
                        flags: readable, writable
                        Unsigned Integer. Range: 1 - 1024 Default: 1
  every-nth-frame     : Every Nth frame
                        flags: readable, writable
                        Unsigned Integer. Range: 1 - 4294967295 Default: 1
  nireq               : number of inference requests
                        flags: readable, writable
                        Unsigned Integer. Range: 1 - 64 Default: 5
  inference-id        : Id for the inference engine to be shared between ovino plugin instances
                        flags: readable, writable
                        String. Default: null
  model-proc          : JSON file with description of input/output layers pre-processing/post-processing
                        flags: readable, writable
                        String. Default: null
  cpu-streams         : Use multiple inference streams/instances for better parallelization and affinity on CPU. Default mode is auto
                        flags: readable, writable
                        Unsigned Integer. Default: 0
  gpu-streams         : Use multiple inference streams/instances for better parallelization and affinity on GPU. Default mode is auto
                        flags: readable, writable
                        Unsigned Integer. Default: 0
  infer-config        : Comma separated list of KEY=VALUE parameters for Inference Engine configuration
                        flags: readable, writable
                        String. Default: ""
  allocator-name      : Registered allocator name to be used
                        flags: readable, writable
                        String. Default: null
  threshold           : Threshold for inference
                        flags: readable, writable
                        Float. Range:               0 -               1 Default:             0.5 
```