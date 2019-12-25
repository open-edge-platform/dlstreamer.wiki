Object tracker (generates GstGvaObjectTrackerMeta, GstVideoRegionOfInterestMeta)

```
Pad Templates:
  SRC template: 'src'
    Availability: Always
    Capabilities:
      video/x-raw(ANY)
                 format: { (string)BGRx, (string)BGRA, (string)BGR, (string)NV12 }
                  width: [ 1, 2147483647 ]
                 height: [ 1, 2147483647 ]
              framerate: [ 0/1, 2147483647/1 ]
  
  SINK template: 'sink'
    Availability: Always
    Capabilities:
      video/x-raw(ANY)
                 format: { (string)BGRx, (string)BGRA, (string)BGR, (string)NV12 }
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
                        String. Default: "gvatrack0"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false
  tracking-type       : Tracking type
                        flags: readable, writable
                        Enum "GstGvaTrackingType" Default: 0, "iou"
                           (0): iou              - IOU tracker
                           (1): short-term       - Short-term tracker
                           (2): zero-term        - Zero-term tracker
```
