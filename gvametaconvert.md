Metadata converter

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
  converter           : Conversion group
                        flags: readable, writable
                        Enum "GstGVAMetaconvertConverterType" Default: 1, "json"
                           (0): tensor2text      - Tensor to text conversion
                           (1): json             - Conversion to GstGVAJSONMeta
                           (2): tensors-to-file  - Tensors to file
                           (3): dump-detection   - Dump detection to GST debug 
                                                   log
                           (4): dump-classification - Dump classification to 
                                                      GST debug log
                           (5): dump-tensors     - Dump tensors to GST debug log
                           (6): add-fullframe-roi - Add fullframe ROI
  include-no-detections: Convert a JSON message with no detections
                         flags: readable, writable
                         Boolean. Default: false
  inference-id         : Select/filter tensor to be converted by GStreamer 
                         element name
                         flags: readable, writable
                         String. Default: null
  layer-name           : Select/filter tensor to be converted by output layer 
                         name
                         flags: readable, writable
                         String. Default: null
  location             : Path to folder
                         flags: readable, writable
                         String. Default: "."
  method               : Conversion method
                         flags: readable, writable
                         Enum "GstGVAMetaconvertMethodType" Default: 0, "all"
                            (0): all              - All conversion
                            (1): detection        - Detection conversion
                            (2): tensor           - Tensor conversion
                            (3): max              - Max conversion
                            (4): index            - Index conversion
                            (5): compound         - Compound conversion
  model                : Select/filter tensor to be converted by model name
                         flags: readable, writable
                         String. Default: null
  name                 : The name of the object
                         flags: readable, writable
                         String. Default: "gvametaconvert0"
  parent               : The parent of the object
                         flags: readable, writable
                         Object of type "GstObject"
  qos                  : Handle Quality-of-Service events
                         flags: readable, writable
                         Boolean. Default: false
  signal-handoffs      : Send signal before pushing the buffer
                         flags: readable, writable
                         Boolean. Default: false
  source               : Source URI
                         flags: readable, writable
                         String. Default: null
  tags                 : JSON object of custom values added to json message
                         flags: readable, writable
                         String. Default: null

Element Signals:
  "handoff" :  void user_function (GstElement* object,
                                   GstBuffer* arg0,
                                   gpointer user_data);

```
