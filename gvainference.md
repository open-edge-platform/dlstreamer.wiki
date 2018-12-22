Pad Templates:
```
  SRC template: 'src'
    Availability: Always
    Capabilities:
      video/x-raw(memory:VASurface)
                 format: { (string)NV12 }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]
      video/x-raw
                 format: { (string)BGRx, (string)BGRA }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]
  
  SINK template: 'sink'
    Availability: Always
    Capabilities:
      video/x-raw(memory:VASurface)
                 format: { (string)NV12 }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]
      video/x-raw
                 format: { (string)BGRx, (string)BGRA }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]
```

Element has no clocking capabilities.
Element has no URI handling capabilities.

Pads:
```
  SINK: 'sink'
    Pad Template: 'sink'
  SRC: 'src'
    Pad Template: 'src'
```

Element Properties:
```
  name                : The name of the object
                        flags: readable, writable
                        String. Default: "gvainference0"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false
  model               : Inference model file path
                        flags: readable, writable
                        String. Default: null
  device              : Inference device plugin CPU or GPU
                        flags: readable, writable
                        String. Default: "CPU"
  labels-file         : File with comma separated labels
                        flags: readable, writable
                        String. Default: null
  batch-size          : number frames for batching
                        flags: readable, writable
                        Unsigned Integer. Range: 1 - 1024 Default: 1 
  threshold           : Threshold for inference
                        flags: readable, writable
                        Float. Range:               0 -               1 Default:             0.5 
  resize-by-inference : OpenVINO does resizing
                        flags: readable, writable
                        Boolean. Default: false
  every-nth-frame     : Every Nth frame
                        flags: readable, writable
                        Unsigned Integer. Range: 0 - 4294967295 Default: 1 
  queue-size          : Depth of inference queue
                        flags: readable, writable
                        Unsigned Integer. Range: 0 - 64 Default: 0 
  cpu-extension       : Inference CPU extension
                        flags: readable, writable
                        String. Default: ""
  gpu-extension       : Inference GPU extension
                        flags: readable, writable
                        String. Default: ""
  inference-id        : Id for the inference engine to be shared between gvainference plugin instances
                        flags: readable, writable
                        String. Default: null
```