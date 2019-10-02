```
Pad Templates:
  SINK template: 'sink'
    Availability: Always
    Capabilities:
      ANY
  
  SRC template: 'src'
    Availability: Always
    Capabilities:
      ANY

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
                        String. Default: "gvafpscounter0"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false
  interval            : The time interval in seconds for which the fps will be measured
                        flags: writable
                        String. Default: "1" Write only
  skip-frames         : The number of frames that will be skipped before measuring fps
                        flags: readable, writable
                        Unsigned Integer. Range: 0 - 4294967295 Default: 0 
```