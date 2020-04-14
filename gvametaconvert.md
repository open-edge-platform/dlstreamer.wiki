Metadata converter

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
  add-empty-results   : Add metadata when inference is run but no results meet the detection threshold
                        flags: readable, writable
                        Boolean. Default: false
  add-tensor-data     : Add raw tensor data in addition to detection and classification labels.
                        flags: readable, writable
                        Boolean. Default: false
  format              : Output format for conversion. Enum: (1) json GstGVAJSONMeta representing inference results. For details on the schema please see the user guide.
                        flags: readable, writable
                        Enum "GstGVAMetaconvertFormatType" Default: 0, "json"
                           (0): json             - Conversion to GstGVAJSONMeta
                           (1): dump-detection   - Dump detection to GST debug log
  name                : The name of the object
                        flags: readable, writable
                        String. Default: "gvametaconvert0"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false
  signal-handoffs     : Send signal before pushing the buffer
                        flags: readable, writable
                        Boolean. Default: false
  source              : User supplied URI identifying the media source associated with the inference results
                        flags: readable, writable
                        String. Default: null
  tags                : User supplied JSON object of additional properties added to each frame's inference results
                        flags: readable, writable
                        String. Default: null

Element Signals:
  "handoff" :  void user_function (GstElement* object,
                                   GstBuffer* arg0,
                                   gpointer user_data);

```
