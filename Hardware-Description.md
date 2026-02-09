# RaccoonBot Hardware

RaccoonBot is an ultra-compact/lightweight 4-axis (4 DOF) robot arm optimized for robot education and research environments.  
It uses Bluetooth 5.0 communication and provides precise movement along with easy connectivity.  
<br>
<img width="500" alt="image" src="https://github.com/user-attachments/assets/b7eebe32-2735-4393-9676-3b0f03478dc5">

<br><br>


# RaccoonBot Detailed Specifications

## Workspace
The workspace of RaccoonBot can be seen in the figure below.
The workspace was measured with the gripper closed.
The workspace may vary slightly depending on whether a gripper is attached and its type.
<div style="display:flex; gap:20px;">
    <img src="https://github.com/user-attachments/assets/0d8f648b-215a-44ee-a312-46fb06ac8a1e" width="35%" height="35%" >
    <img src="https://github.com/user-attachments/assets/2ccf4af6-2a99-4d52-a4e7-6768318c790b"  width="35%" height="35%" >
</div>
(Unit: mm)

<br><br>

## Base Coordinate System
RaccoonBot operates based on the Base Coordinate System. <br>
The origin of the robot base coordinate system is located on the user's work table plane, and the detailed directions can be seen in the figure below.<br>
<div style="display:flex; gap:20px;">
    <img src="https://github.com/user-attachments/assets/f27b26c2-e0a2-4c02-8f72-ed9420e5c338" width="15%" height="15%" >
    <img src="https://github.com/user-attachments/assets/78f2e275-88ec-4dc1-ba88-434b97837d0a" width="25%" height="25%" >
    <img src="https://github.com/user-attachments/assets/598bc554-09d5-4da6-8cae-b0d98192544b" width="25%" height="25%" >
</div>

<br><br>

## Home Position
Home Position refers to the reference position of RaccoonBot before it beings moving.<br>
The exact angles of each joint are shown in the figure below.<br>

<img src="https://github.com/user-attachments/assets/4208ae79-61bb-4d00-9474-b4d997548a60" width="50%" height="90%" >

<br><br>

## Dimensions
The overall dimensions of RaccoonBot are as follows.  
These are used as size parameters for Kinematics/Inverse Kinematics calculations.  
Detailed dimensions can be found in the figure below.  
The center position of the end effector may vary slightly depending on the type of gripper.  

<img src="https://github.com/user-attachments/assets/75db4a68-38e7-403c-b3ce-27d534c75818" width="60%" height="60%" >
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