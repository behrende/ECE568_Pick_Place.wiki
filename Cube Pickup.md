# Cube Pickup

## RoboArm commands

[RoArm-M2-S control commands](https://www.waveshare.com/wiki/RoArm-M2-S_Robotic_Arm_Control)

A basic XYZ command uses T: 1041. To move to (235mm, 0mm, 234mm) with gripper closed:

    {"T": 1041, "x": 235, "y": 0, "z": 234, "t": 3.14}

Where x is the axis directly ahead of the arm, y is the axis running side-to-side, and z is up/down. "t" is in radians, so 3.14 = 180 degrees, or a fully closed gripper. Only one side of the gripper moves.
