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
                        String. Default: "gvaclassify0"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false
  model               : Inference model file path
                        flags: readable, writable
                        String. Default: null
  object-class        : Object class
                        flags: readable, writable
                        String. Default: ""
  device              : Inference device plugin CPU or GPU
                        flags: readable, writable
                        String. Default: "CPU"
  meta-format         : Meta format hint
                        flags: readable, writable
                        String. Default: null
  batch-size          : number frames for batching
                        flags: readable, writable
                        Unsigned Integer. Range: 1 - 1024 Default: 1 
  every-nth-frame     : Every Nth frame
                        flags: readable, writable
                        Unsigned Integer. Range: 1 - 4294967295 Default: 1 
  queue-size          : Depth of inference queue
                        flags: readable, writable
                        Unsigned Integer. Range: 1 - 64 Default: 2 
  cpu-extension       : Inference CPU extension
                        flags: readable, writable
                        String. Default: ""
  gpu-extension       : Inference GPU extension
                        flags: readable, writable
                        String. Default: ""
  inference-id        : Id for the inference engine to be shared between ovino plugin instances
                        flags: readable, writable
                        String. Default: null
  labels              : Files with comma-separated list of labels
                        flags: readable, writable
                        String. Default: null
```