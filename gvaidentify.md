Object/face recognition: match re-identification feature vector against registered feature vectors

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
                        String. Default: "gvaidentify0"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false
  model               : Inference model file path
                        flags: readable, writable
                        String. Default: null
  gallery             : JSON file with list of image examples for each known 
                        object/face/person. See samples for JSON format examples
                        flags: readable, writable
                        String. Default: ""
  threshold           : Identification thresholdfor object comparison versus 
                        objects in the gallery
                        flags: readable, writable
                        Float. Range:               0 -               1 Default:             0,7 
  tracker             : Enable position-based object tracker. The tracker assigns 
                        object_id to all tracked objects and smooths identification 
                        results over period of time
                        flags: readable, writable
                        Boolean. Default: false
```