Calls Python function on each frame and passes gi.repository.Gst.Buffer as parameter

```sh
Pad Templates:
  SRC template: 'src'
    Availability: Always
    Capabilities:
      ANY
  
  SINK template: 'sink'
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
  arg                 : String argument for Python class initialization
                        flags: readable, writable
                        String. Default: null
  class               : Python class name
                        flags: writable
                        String. Default: "" Write only
  function            : Python function name
                        flags: readable, writable
                        String. Default: "process_frame"
  module              : Python module name
                        flags: writable
                        String. Default: "" Write only
  name                : The name of the object
                        flags: readable, writable
                        String. Default: "gvapython0"
  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"
  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: false

```
