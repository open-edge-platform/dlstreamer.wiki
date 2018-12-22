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
                        String. Default: "gvametaconvert0"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false
  converter           : Conversion group
                        flags: readable, writable
                        String. Default: "json"
  method              : Conversion method
                        flags: readable, writable
                        String. Default: null
  model               : Select/filter tensor to be converted by model name
                        flags: readable, writable
                        String. Default: null
  layer-name          : Select/filter tensor to be converted by output layer name
                        flags: readable, writable
                        String. Default: null
  inference-id        : Select/filter tensor to be converted by GStreamer element name
                        flags: readable, writable
                        String. Default: null
  signal-handoffs     : Send signal before pushing the buffer
                        flags: readable, writable
                        Boolean. Default: false
  labels-file         : comma separated file with labels
                        flags: readable, writable
                        String. Default: null
```

Element Signals:
```
  "handoff" :  void user_function (GstElement* object,
                                   GstBuffer* arg0,
                                   gpointer user_data);
```