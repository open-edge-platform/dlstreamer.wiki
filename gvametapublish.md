Generic metadata publisher

```
Pad Templates:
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
  file-format         : [method= file] The following values are acceptable:
                            'json' (the whole file is valid JSON array element is inference results per frame),
                            'json-lines' (each line is valid JSON with inference results per frame)
                        flags: readable, writable
                        String. Default: "json"
  file-path           : [method= file] Absolute path to output file for publishing inferences.
                        flags: readable, writable
                        String. Default: "stdout"
  method              : Publishing method. Set to one of: 'file', 'mqtt', 'kafka'
                        flags: readable, writable
                        Enum "GstGVAMetaPublishMethodType" Default: 1, "file"
                           (1): file             - File publish
                           (2): mqtt             - MQTT publish
                           (3): kafka            - Kafka publish
  mqtt-client-id      : [method= mqtt] Unique identifier for the MQTT client
                        flags: readable, writable
                        String. Default: null
  name                : The name of the object
                        flags: readable, writable
                        String. Default: "gvametapublish0"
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
  topic               : [method= kafka | mqtt] Topic on which to send broker messages
                        flags: readable, writable
                        String. Default: null

Element Signals:
  "handoff" :  void user_function (GstElement* object,
                                   GstBuffer* arg0,
                                   gpointer user_data);

```
