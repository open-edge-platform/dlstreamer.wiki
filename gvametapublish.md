Generic metadata publisher

```sh
Pad Templates:
  SRC template: 'src'
    Availability: Always
    Capabilities:
      video/x-raw
                 format: { (string)BGRx, (string)BGRA, (string)BGR, (string)NV12, (string)I420 }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]
      video/x-raw(memory:VASurface)
                 format: { (string)NV12 }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]
  
  SINK template: 'sink'
    Availability: Always
    Capabilities:
      video/x-raw
                 format: { (string)BGRx, (string)BGRA, (string)BGR, (string)NV12, (string)I420 }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]
      video/x-raw(memory:VASurface)
                 format: { (string)NV12 }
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
  address             : [method= kafka | mqtt] Broker address
                        flags: readable, writable
                        String. Default: null
  clientid            : [method= kafka | mqtt] Broker client identifier
                        flags: readable, writable
                        String. Default: null
  filepath            : [method= file] Absolute path to output file for                               published inferences.
                        flags: readable, writable
                        String. Default: "stdout"
  host                : [method= kafka | mqtt] Broker host
                        flags: readable, writable
                        String. Default: null
  method              : Publishing method. Set to one of: 'file', 'mqtt',                             'kafka'
                        flags: readable, writable
                        Enum "GstGVAMetaPublishMethodType" Default: 1, "file"
                           (1): file             - File publish
                           (2): mqtt             - MQTT publish
                           (3): kafka            - Kafka publish
  name                : The name of the object
                        flags: readable, writable
                        String. Default: "gvametapublish0"
  outputformat        : [method= file] Output format of published file. Set to                        one of: 'stream' (raw inference per line) or 'batch'                          (each file holds array of JSON inferences)
                        flags: readable, writable
                        String. Default: "batch"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false
  signal-handoffs     : Send signal before pushing the buffer
                        flags: readable, writable
                        Boolean. Default: false
  timeout             : [method= kafka | mqtt] Broker timeout
                        flags: readable, writable
                        String. Default: null
  topic               : [method= kafka | mqtt] Topic on which to send broker                          messages
                        flags: readable, writable
                        String. Default: null

Element Signals:
  "handoff" :  void user_function (GstElement* object,
                                   GstBuffer* arg0,
                                   gpointer user_data);

```
