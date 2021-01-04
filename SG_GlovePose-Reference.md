(WIP)
This page deal with the GlovePose from SenseGloves. 

# Overview
The SG_GlovePose is a class containing all positions- and rotations that can be used to represent a SenseGlove Exoskeleton in 3D space. It is specific to the SenseGlove, hence the SG_ prefix. The SG_GlovePose consists of four variables:

The **isRight** boolean variable shows that this SG_GlovePose was generated for a right hand (if true) - or left hand (if false). Its mainly used to match a pose to the appropriate (virtual) glove.

The **gloveAngles** parameter represents the articulation of the exoskeleton joints, in radians, relative to the previous linkage. It is a 5x5 array of Vectors (Vect3D), which represents these angles as Pronation/Supination (x), Flexion/Extension (y) and Abduction/Adduction (z) of said joint. The first index indicates the finger, from thumb (0) to pinky (4), while the second indicates the joint of the exoskeleton. It does not include the fingertip.

The **jointPositions** represent the position of the hand joints in 3D space, in millimeters, relative to the wrist (0, 0, 0).  JointPositions is a 5x6 array of Vectors (Vect3D). The first index of this array indicates the finger, from thumb (0) to pinky (4), while the second indicates the joint of the exoskeleton, including the fingertips. Use these to draw a wireframe, or to calculate the distance between finger joints.

The **jointRotations** represent the 3D (quaternion) rotation relative to the wrist. Note that "relative to the wrist" does not take into account the (IMU) rotation of the glove. JointRotations is a 5x6 array of Quaternions (Quat). The first index of this array indicates the finger, from thumb (0) to pinky (4), while the second indicates the joint of the exoskeleton, including the fingertips. 


# Coordinate System
- The x-axis 
- The y-axis 
- The z-axis   

When working with joint angles, note that pronation/supination and abduction/adduction have opposite signs (+/-) for a left- and right hand due to them being opposite sides of the body.
- Pronation / Supination, a.k.a. the twist of the exoskeleton, is the angle around the x-axis (roll)..
- Flexion / Extension of the exoskeleton is the angle around the y-axis (pitch)
- Abduction / Adduction, a.k.a. the spreading of the fingers, is the angle around the z-axis (yaw)  