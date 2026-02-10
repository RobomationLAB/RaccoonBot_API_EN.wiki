# RaccoonBot Hardware

RaccoonBot is an ultra-compact/lightweight 4-axis (4 DOF) robot arm optimized for robot education and research environments.  
It uses Bluetooth 5.0 communication and provides precise movement along with easy connectivity.  
<br>
<img width="500" alt="image" src="https://github.com/user-attachments/assets/43354452-da28-46c1-9c09-dc4abf1b9648">

<br><br>

# RaccoonBot Detailed Specifications

## Workspace
The workspace of RaccoonBot can be seen in the figure below.
The workspace was measured with the gripper closed.
The workspace may vary slightly depending on whether a gripper is attached and its type.
<div style="display:flex; gap:20px;">
    <img src="https://github.com/user-attachments/assets/0d8f648b-215a-44ee-a312-46fb06ac8a1e" width="40%" height="40%" >
    <img src="https://github.com/user-attachments/assets/2ccf4af6-2a99-4d52-a4e7-6768318c790b"  width="36%" height="36%" >
</div>
(Unit: mm)

<br><br>

## Base Coordinate System
RaccoonBot operates based on the Base Coordinate System. <br>
The origin of the robot base coordinate system is located on the user's work table plane, and the detailed directions can be seen in the figure below.<br>
<div style="display:flex; gap:20px;">
    <img src="https://github.com/user-attachments/assets/f27b26c2-e0a2-4c02-8f72-ed9420e5c338" width="21%" height="21%" >
    <img src="https://github.com/user-attachments/assets/e3bf9943-f383-4c68-a287-2e5079df91f1" width="40%" height="40%" >
    <img src="https://github.com/user-attachments/assets/b3ede1ee-51a1-4aa1-8cea-69544f637297" width="35%" height="35%" >
</div>

<br><br>

## Home Position
Home Position refers to the reference position of RaccoonBot before it beings moving.<br>
The exact angles of each joint are shown in the figure below.<br>

<img src="https://github.com/user-attachments/assets/59d43f74-864c-42ab-a5eb-11143db1cf7f" width="50%" height="90%" >

<br><br>

## Dimensions
The overall dimensions of RaccoonBot are as follows.  
These are used as size parameters for Kinematics/Inverse Kinematics calculations.  
Detailed dimensions can be found in the figure below.  
The center position of the end effector may vary slightly depending on the type of gripper.  

<img src="https://github.com/user-attachments/assets/d5bee2a6-a314-4c84-b0c0-67ad50a1d330" width="60%" height="60%" >
<br>(Unit: mm) <br><br>
<br>

## RaccoonBot Device Specifications

| Item | Content | Description |
| --- | --- | --- |
| Size | 93mm × 118mm × 180mm | Length × Width × Height |
| Weight | 825g | Excluding gripper |
| Workspace | Radius: 240°, Distance: 295mm | Including gripper |
| Battery | Li-ion 3.7V, 3500mAh |  |
| Actuator | Micro-step driven stepper motor | Built-in reducer |
| End Effector | Gripper |  |

<br><br>

## RaccoonBot Axis Specifications

| Axis | Working Range | Remarks |
| --- | --- | --- |
| Joint 1 | -120° ~ +120° | - |
| Joint 2 | -90° ~ +30° | - |
| Joint 3 | -150° ~ 0° | - |
| Joint 4 | -105° ~ +105° | - |

<br><br>

# RaccoonBot Functions

| Item | Content | 
| --- | --- | 
| Robot Arm Control | Move to target coordinates and pick up objects | 
| End Effector Control | Gripper open/close control |
| Peripheral Expansion | Connectable to external peripherals such as conveyors |
| Sound Generation | 88-key piano sounds and various melody outputs |