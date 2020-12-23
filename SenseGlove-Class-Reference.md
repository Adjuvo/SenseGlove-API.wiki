(WIP)
This guide deals with the SenseGlove class that is used by our Core API. 
It extends off the HapticGlove Class.


- All functions prefixed with _'Get'_ ( _Get_ HandPose(...), _Get_ Sensordata(...) ) will update one or more of its input variables to the device's latest data. These functions will return true if all succeeded, and will return false if the device is not connected, or if some data was missing. If you create a new instance of a SenseGlove class yourself, without using one of the static GetSenseGlove(s) functions, these _'Get'_ functions will always return false.