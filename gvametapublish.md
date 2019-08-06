Publish inference results obtained from `gvametaconvert` to json file, Kafka or MQTT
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
                        String. Default: "gvametapublish0"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false
  method              : Publishing method. Set to one of: 'file'
                        flags: readable, writable
                        Enum "GstGVAMetaPublishMethodType" Default: 0, "file"
                           (0): file             - File publish
  filepath            : [method= file] Absolute path to output file for 
                        published inferences.
                        flags: readable, writable
                        String. Default: null
  outputformat        : [method= file] Output format of published file. Set to 
                        one of: 'stream' (raw inference per line) or 'batch' 
                        (each file holds array of JSON inferences)
                        flags: readable, writable
                        String. Default: "batch"
  signal-handoffs     : Send signal before pushing the buffer
                        flags: readable, writable
                        Boolean. Default: false

Element Signals:
  "handoff" :  void user_function (GstElement* object,
                                   GstBuffer* arg0,
                                   gpointer user_data);
```