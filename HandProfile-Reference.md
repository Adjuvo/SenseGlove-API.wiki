(WIP)

A `HandProfile` is data class that contains the variables required for any `HapticGlove` to calculate a [`HandPose`](https://github.com/Adjuvo/SenseGlove-API/wiki/HandPose-Reference).

Since the API is built to support multiple types of hand tracking over time, each with their own calibration methods, this class is used to add more variables without the function signature changing from `HapticGlove.GetHandPose(BasicHandModel, HandProfile, HandPose)`. The HapticGlove (sub)classes select which of the variables to use from the HandProfile.

## SG_HandProfile
The `HandProfile` differs from the `SG_HandProfile` in the `SGCore.SG` namespace: The SG_HandProfile contains the variables required for a `SenseGlove` to calculate one's HandPose. 

The SG_HandProfile contains three variables:

The **solver** parameter determines how the hand angles are calculated. At the moment, only the Interpolation solver is available.

The **interpolationSet** contains the (calibrated) sensor-to-handAngle interpolation sets. This set of variables is used to calculate the HandPose when using the Interpolation solver.

The **fingerThimbleOffset** is an array of size 5, which contains the offset (in mm) from the tip of the last exoskeleton linkage to the fingertip. It is sorted by finger, from Thumb [0] to Pinky [4] It is used to calculate fingertip distance, and will be used for alternate solvers in the future.

