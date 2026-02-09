

This document provides **various examples using the RaccoonBot Python API**.  
You can learn how to utilize the API by running the examples one by one.

<br>

# 1. Checking Joint Range

### ✅ Example - Understanding RaccoonBot Joint Motion Range
This is an activity to manually move RaccoonBot's arm joints to check how far the robot can move in each direction.  
It covers basic concepts that you must know when controlling or programming RaccoonBot.


### 🎯 Learning Objectives 
1. Understand the motion range in which each joint of RaccoonBot can move.  

2. Understand the workable area (Workspace) based on the joint ranges.  
3. Measure and analyze the observed joint angles through the console log or scope.  
4. Understand that actual industrial robots also have limitations in joint movements. 


### ▶️ Activity Instructions 
1. Move the joints manually  
Move RaccoonBot's arm with your hand.  
If you apply too much force, it may break, so move it gently only until the movement stops.<br><br>
The motion range for each joint of RaccoonBot is as follows:  
Joint 1: -120º ~ 120º  
Joint 2: -90º ~ 30º  
Joint 3: -150º ~ 0º  
Joint 4: -105º ~ 105º  

2. You can check the angle of each joint in real-time using the console log or scope.  
The output order of joint angles in the log is Joint 1, Joint 2, Joint 3, Joint 4.  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

while True:
    # Get and print the angle values of all joints.
    value = raccoon.encoder(-1)
    print(value)
    wait(100)

    # Get and print the angle value of the first joint.
    # value = raccoon.encoder(1)
    # print(value)

    # Get and print the angle value of the second joint.
    # value = raccoon.encoder(2)
    # print(value)

    # Get and print the angle value of the third joint.
    # value = raccoon.encoder(3)
    # print(value)

    # Get and print the angle value of the fourth joint.
    # value = raccoon.encoder(4)
    # print(value)

# You can stop the code execution by pressing ctrl+c.
```


### 🔍 Inquiry Activities 
Create various poses and record the log values.  
1. A pose with the arm stretched out  
2. A pose good for picking up blocks  
3. A pose with the arm folded as much as possible  


### ➡️ Learn More  
If you want to know more about RaccoonBot's workspace, you can check the link below.  
[**RaccoonBot Workspace**](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/Hardware-Description#workspace) 


<br><br>


# 2. Joint Control Mode

### ✅ Example – Understanding RaccoonBot Control Modes (Velocity Control vs Angle Control)
This is an activity to learn how to control joints according to RaccoonBot's control modes.  

RaccoonBot provides two joint control methods (Velocity Control / Angle Control).  
In this example, we will compare how these two control modes differ by directly running the code.  
In Velocity Control mode, the joint rotates at the input speed value,  
while in Angle Control mode, the joint automatically moves to the target angle.  
These two control methods are very important concepts that must be selected appropriately according to the robot's purpose and function.


### 🎯 Learning Objectives 
1. Understand the difference between RaccoonBot's velocity control and angle control.

2. Confirm that the direction of joint movement changes according to the sign (+, -) in velocity control.
3. Understand the flow of 'Set Target Angle → Move → Wait' control.
4. Understand why the two control modes cannot be used simultaneously.


### ▶️ Activity Instructions 
1. Move joints in Velocity Control Mode  
Set RaccoonBot to Velocity Control Mode.  
Rotate Joint 3 at speed +100 for 2 seconds, then set the speed to 0 to stop.  
Through this process, you can understand the basic operating principle of velocity control.

2. Move joints in Angle Control Mode  
In the next step, RaccoonBot switches to Angle Control Mode.  
Based on the current joint position, move Joint 3 by changing the target angle to -140°.
It automatically controls via an internal algorithm and waits until the target angle is reached.  
Through this, you can see that angle control is a more precise and goal-oriented control method than velocity control.
<br>  
The angle control speed is the maximum speed during automatic control operation.  
The internal algorithm automatically calculates and applies the optimal speed. 


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Velocity Control Mode
# Set Joint 3 to speed 100.
raccoon.velocity(3, 100)
# Wait for 2 seconds
wait(2000)

raccoon.velocity(3, 0)
wait(1000)

# Angle Control Mode
# Move Joint 3 to -140 degrees.
raccoon.degree_to(3, -140)
```


### 🔍 Inquiry Activities 
Create various poses and record the log values.  
1. Try changing values for other joints like joint1, joint2 in Velocity Control Mode.

2. Try changing the target angle to 0°, -90°, -120°, etc., in Angle Control.
3. Discuss which method is appropriate for which situation between velocity control and angle control.


<br><br>


# 3. Joint Base Position

### ✅ Example – Understanding RaccoonBot Reference Poses
Execute various reference poses that RaccoonBot can move to by default in Angle Control Mode, and understand what each position means.  
Reference poses play a very important role in robot initialization, storage, and preparation for operation when controlling or programming RaccoonBot.


### 🎯 Learning Objectives 
1. Understand the meaning of reference poses (zero / park / home) provided by RaccoonBot.

2. Change joint angles with code to check the actual shape of each pose.
3. Think about why initial robot position setting is important.
4. Understand how to maintain consistency in robot motion through reference poses.


### ▶️ Activity Instructions 
Set the joint angles suitable for each reference pose in the code and directly check what pose RaccoonBot moves to.

1) Zero Position (Reference Point Pose)
A pose where the angle of all joints is 0º.  
It takes the form of lifting the arm "straight up".  
Joint Angle Values: [0, 0, 0, 0]  

2) Park Position (Storage Pose)  
A pose designed to take up the smallest space when storing RaccoonBot.  
Joint Angle Values: [0, 25, -145, -60]  

3) Home Position (Initial Pose)  
The basic initial pose that RaccoonBot automatically moves to when turned on.  
Most movements start based on this position.  
Joint Angle Values: [0, -10, -140, 60]  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# 1) Zero Position (Reference Point Pose)
# Move Joints 1~4 to 0, 0, 0, 0 degrees respectively.
raccoon.degree_to(0, 0, 0, 0)
wait(1000)

# 2) Park Position (Storage Pose)
# Move Joints 1~4 to 0, 25, -145, -60 degrees respectively.
raccoon.degree_to(0, 25, -145, -60)
wait(1000)

# 3) Home Position (Initial Pose)
# Move Joints 1~4 to 0, -10, -140, 60 degrees respectively.
raccoon.degree_to(0, -10, -140, 60)
wait(1000)
```


### 🔍 Inquiry Activities 
1. Try changing the joint angles directly in the code to create various poses.

2. Try adjusting one joint at a time from the Home Position.
3. Try creating "My own new storage pose".


### ➡️ Learn More  
If you want to know more about RaccoonBot's Home position, you can check the link below.  
[**RaccoonBot Home Position**](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/hardware-description#home-position) 


<br><br>


# 4. Joint Velocity Control 1

### ✅ Example – Understanding RaccoonBot Joint Velocity Control
This is an activity to operate RaccoonBot's joints in Velocity Control Mode and check which direction each joint moves.  
Velocity control is a particularly useful control method for continuous movements or gesture expressions.  

In this example, after initializing RaccoonBot to the Home pose, we rotate each joint's speed in the order of +50 → Stop → -50 → Stop.  
Through this, you can understand the meaning of velocity values and the direction of joint rotation.  


### 🎯 Learning Objectives 
1. Understand the meaning (direction / magnitude) of RaccoonBot's joint velocity values.

2. Rotate each joint individually at + speed, then rotate simultaneously at - speed to observe the difference.
3. Understand the difference between velocity control and angle control and be able to select the appropriate control method according to the situation.
4. Understand why Home pose initialization is important when experimenting with motion.


### ▶️ Activity Instructions 
1. Initialize RaccoonBot to Home Pose   
When the code runs, RaccoonBot first moves to the Home pose.  
The Home position is the standard pose when starting velocity control or angle control experiments.  

2. Set to Velocity Control Mode  
When initialization is complete, RaccoonBot switches to Velocity Control Mode.  
In Velocity Control Mode, you enter speed values [-100~+100] to rotate the joints.  

3. Rotate each joint in order at +50 speed  
In the order of Joint 1 → 2 → 3 → 4, rotate each joint at +50 speed for 1 second and then stop.

4. Rotate all joints simultaneously at -50 speed  
Rotate all joints simultaneously at -50 speed for 1 second and then stop.  
Through this, you can more clearly observe the difference in rotation direction according to + speed and - speed.  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Home Position (Initial Pose)
raccoon.degree_to(0, -10, -140, 60)

# Move Joint 1 at +50 speed for 1 second.
raccoon.velocity(1, 50)
wait(1000)
raccoon.velocity(1, 0)

# Move Joint 2 at +50 speed for 1 second.
raccoon.velocity(2, 50)
wait(1000)
raccoon.velocity(2, 0)

# Move Joint 3 at +50 speed for 1 second.
raccoon.velocity(3, 50)
wait(1000)
raccoon.velocity(3, 0)

# Move Joint 4 at +50 speed for 1 second.
raccoon.velocity(4, 50)
wait(1000)
raccoon.velocity(4, 0)

# Move all joints simultaneously at -50 speed for 1 second.
raccoon.velocity(-50, -50, -50, -50)
wait(1000)

# Stop movement of all joints.
raccoon.velocity(0, 0, 0, 0)
wait(1000)
```


### 🔍 Inquiry Activities 
1. Compare movements directly by changing speeds to various values like +20, +80, -30.

2. Try inputting different speeds for all joints and observe.  
(e.g., Joint1 = +50, Joint2 = -30, etc..)
3. Compare starting from the Home pose versus starting from an arbitrary pose.


<br><br>


# 5. Joint Velocity Control 2

### ✅ Example – Controlling Multiple Joints Simultaneously with Velocity
This is an activity to operate RaccoonBot's four joints simultaneously in Velocity Control Mode and  
check which direction each joint moves according to the speed value (+/-).  

In this example, all joint speeds are simultaneously rotated in the order of +50 -> Stop -> -50 -> Stop.  
Through this, you can understand the meaning of velocity values and the direction of joint rotation.  

### 🎯 Learning Objectives 
1. Understand the meaning (direction / magnitude) of RaccoonBot's velocity control values.

2. Rotate multiple joints simultaneously at the same speed and observe the difference in movement direction according to the sign (+, -).
3. Understand the difference between velocity control and angle control and be able to select the appropriate control method according to the situation.
4. Understand why Home pose initialization is important when experimenting with motion.


### ▶️ Activity Instructions 
1. Initialize RaccoonBot to Home Pose  
When the code runs, RaccoonBot first moves to the Home pose.  
The Home position is the standard pose when starting velocity control or angle control experiments.  

2. Set to Velocity Control Mode  
When initialization is complete, RaccoonBot switches to Velocity Control Mode.  
In Velocity Control Mode, you enter speed values [-100~+100] to rotate the joints.  

3. Rotate all joints simultaneously at +50 speed  
Set the speed of all joints to +50 and rotate for 1 second.  
Joint 1: Counter-clockwise / Joints 2~4: Upward direction  

4. Stop all joints  
Set the speed value to 0 to stop the joints.  

5. Rotate all joints simultaneously at -50 speed  
Set the speed of all joints to -50 and rotate for 1 second.  
Joint 1: Clockwise / Joints 2~4: Downward direction  
Through this, you can clearly understand the difference in rotation direction between + speed and - speed.  

6) Stop all joints  
Set the speed value back to 0 to end the operation.  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Home Position (Initial Pose)
raccoon.degree_to(0, -10, -140, 60)

# Move all joints simultaneously at +50 speed for 1 second.
raccoon.velocity(-1, 50)
wait(1000)
raccoon.velocity(-1, 0)
wait(1000)

# Move all joints simultaneously at -50 speed for 1 second.
raccoon.velocity(-1, -50)
wait(1000)
raccoon.velocity(-1, 0)
wait(1000)
```


### 🔍 Inquiry Activities 
1. Compare movements by changing speeds to various values like +20, +80, -30, -70.

2. Try putting different speed values into each joint.  
(e.g., Joint1=+40, Joint2=-60, etc.)
3. Compare results when starting from Home versus starting from an arbitrary location.


<br><br>


# 6. Joint Acceleration/Deceleration Control 1

### ✅ Example – Controlling Joint Velocity with Deceleration
Learn how to control RaccoonBot's joints in a 'deceleration' manner in Velocity Control Mode.  

First, rotate the joint quickly, then reduce the speed at regular intervals to stop it.  
Deceleration control, which reduces speed at a constant rate, is an important technique used to make the robot stop more smoothly and stably.  

Also, through the console's scope, you can observe in real-time how changes in speed affect joint angles.


### 🎯 Learning Objectives 
1. Understand the meaning and rotation direction of velocity values (–100 ~ +100) in Velocity Control Mode.

2. Decrease joint speed at regular intervals to learn the principle of deceleration control.
3. Analyze joint movement changes due to deceleration through the console scope.
4. Understand the difference between a quick stop (sudden stop) and a deceleration stop.


### ▶️ Activity Instructions 
1. Move joint to the end for deceleration test  
Move RaccoonBot to the clockwise end limit.  

2. Start at maximum speed  
Set Joint 1 speed to +100 to start rotating counter-clockwise.  
Rotate for 1 second and then start deceleration.  

3. Execute deceleration  
Decrease the speed of Joint 1, which is rotating counter-clockwise, by -10 every 0.5 seconds, repeating 10 times.  
You can see the joint stopping smoothly as the speed gradually decreases.  

4. Completely stop the joint  
When deceleration is finished, set the speed to 0 to completely stop the joint.  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Move Joint 1 at -100 speed for 4 seconds.
raccoon.velocity(1, -100)
wait(4000)
raccoon.velocity(1, 0)
wait(1000)

# Set Joint 1 speed to +100.
speed = 100
raccoon.velocity(1, speed)
wait(1000)

# Decelerate speed by -10 every 0.5 seconds. (100 -> 0)
# Repeat this 10 times.
acc = -10
for i in range(10):
    speed = speed + acc
    raccoon.velocity(1, speed)
    wait(500)

# Finally, Joint 1 speed becomes 0 and movement stops.
```


### 🔍 Inquiry Activities 
1. Change the deceleration interval to –5, –20, etc., and compare the difference in movement.

2. Change the deceleration time to 0.2 seconds, 1 second, etc., to observe the difference in stopping feeling.
3. Perform the same deceleration experiment on Joints 2, 3, and 4 and analyze if there are differences between joints.
4. Compare the difference between a quick sudden stop (setting speed immediately to 0) and a deceleration stop.


<br><br>


# 7. Joint Acceleration/Deceleration Control 2

### ✅ Example - Moving Joints Smoothly with Acceleration/Deceleration
Learn how to control RaccoonBot's joints using acceleration and deceleration methods in Velocity Control Mode.  

Acceleration/deceleration control is a core technology that makes actual robot movements safer and smoother,  
used to prevent sudden stops and reduce robot shaking.  

### 🎯 Learning Objectives 
1. Understand the meaning of acceleration and deceleration in Velocity Control Mode.

2. Learn the principle of acceleration/deceleration algorithms that change speed at regular cycles using loops.
3. Experience the difference between sudden acceleration/deceleration and smooth acceleration/deceleration.


### ▶️ Activity Instructions 
1. Accelerate Joint 3 from 0 to +100  
Start Joint 3 speed at 0 and increase by +10 every 0.2 seconds to accelerate in a total of 10 steps.  
→ You can confirm the arm rising upwards while getting faster.  

2. Maintain maximum speed  
When acceleration is complete, Joint 3 speed is +100.  
Maintain this state for 1 second to observe the constant speed motion.  

3. Decelerate Joint 3 to stop smoothly  
Decrease the speed by -10 every 0.2 seconds to slowly reduce speed in a total of 10 steps.  
→ The joint stops naturally and stably.  

4. Rotate Joint 2 at –100  
Set Joint 2 speed to –100 to quickly move downward with the arm fully extended.  
Maintain this state for 0.6 seconds.  

5. Decelerate Joint 2 to stop slowly  
Increase by +10 every 0.25 seconds to decelerate in a total of 10 steps until speed reaches 0.  
→ You can confirm the rapidly descending arm stopping increasingly smoothly.  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Set Joint 3 speed to 0.
speed = 0
raccoon.velocity(3, speed)

# Accelerate speed by +10 every 0.2 seconds. (0 -> 100)
# Repeat this 10 times. 
acc = 10
for i in range(10):
    speed = speed + acc
    raccoon.velocity(3, speed)
    wait(200)
wait(1000)

# Decelerate speed by -10 every 0.2 seconds. (100 -> 0)
# Repeat this 10 times.
acc = -10
for i in range(10):
    speed = speed + acc
    raccoon.velocity(3, speed)
    wait(200)
wait(1000)

# Set Joint 2 speed to -100.
speed = -100
raccoon.velocity(2, speed)
wait(600)

# Decelerate speed by +10 every 0.25 seconds. (-100 -> 0)
# Repeat this 10 times.
acc = 10
for i in range(10):
    speed = speed + acc
    raccoon.velocity(2, speed)
    wait(250)
```


### 🔍 Inquiry Activities
1. Change acceleration time (0.2s → 0.1s or 0.3s) and compare the difference in movement.

2. Change deceleration steps to 5 or 20 steps to experiment with smoother deceleration.
3. Observe acceleration/deceleration curves on the scope and analyze which curve is the smoothest.


### ⚠️ Caution
Each joint moves in the following direction according to speed.  
| | [+] | [-] |  
| :---: | :---: | :---: |  
| Joint 1 | Counter-Clockwise | Clockwise |  
| Joint 2 | Up | Down |  
| Joint 3 | Up | Down |  
| Joint 4 | Up | Down |  


<br><br>


# 8. Joint Angle Control 1

### ✅ Example – Understanding RaccoonBot Angle Control
This is an activity to operate RaccoonBot's joints in Angle Control Mode and directly verify the method of "automatically moving to the target angle".  
Since Angle Control Mode automatically moves towards the target position based on the joint angle,  
it is a very important function in robot control requiring precise movements.  

In this example, we set target angles for Joints 1→2→3→4 in order,  
and practice the process of waiting until each joint reaches the specified position accurately.


### 🎯 Learning Objectives 
1. Understand the operation method of RaccoonBot's Angle Control Mode.

2. Learn the principle that the robot automatically moves to the target position when joint angles are set.
3. Understand the process of confirming arrival through the "Wait" action.
4. Understand why angle-based control is important for precise pose control.
5. Learn how to control multiple joints individually or simultaneously.


### ▶️ Activity Instructions 
1. Set to Angle Control Mode  
Set RaccoonBot to Angle Control Mode.  
In this mode, if you input the target angle for each joint, it automatically moves to that location.  

2. Move joints in order  
Joints move to new angles one by one in the following order.  
Joint 1 → +30°  
Joint 2 → -30°  
Joint 3 → -90°  
Joint 4 → +30°  
For each movement, wait until the target angle is reached before proceeding to the next step.  

3. Move Joint 1 again using relative movement  
Move from the existing Joint 1 value (+30°) by adding –60° to reach –30°.  
In this process, you can understand the concept of "relative movement".  

4. Move four joints simultaneously  
In the final step, input the following 4 angles at once to move all four joints simultaneously to the target position (Home position).  
Joint 1	→ 0°  
Joint 2	→ +10°  
Joint 3	→ -140°  
Joint 4	→ +60°  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Move Joint 1 to 30°.
raccoon.degree_to(1, 30)

# Move Joint 2 to -30°.
raccoon.degree_to(2, -30)

# Move Joint 3 to -90°.
raccoon.degree_to(3, -90)

# Move Joint 4 to -30°.
raccoon.degree_to(4, 30)

# Move Joint 1 by adding -60° to current angle.
raccoon.degree_by(1, -60)

# Move Joints 1~4 to 0°, -10°, -140°, 60° respectively. Wait until all joints complete movement.
raccoon.degree_to(0, -10, -140, 60)
```


### 🔍 Inquiry Activities
1. Try manually changing the target angle of one of Joints 1, 2, 3, 4 and compare how the robot reacts.

2. Experiment with moving 4 joints simultaneously to different angles.
3. Directly compare the difference between Velocity Control Mode and Angle Control Mode, and discuss when to use which method.
4. Think about what problems occur if you set the target angle excessively or out of range.


### ⚠️ Caution
The motion range for each joint is as follows:  
Joint 1: -120º ~ +120º  
Joint 2: -90º ~ +30º  
Joint 3: -150º ~ 0º  
Joint 4: -105º ~ +105º  


<br><br>


# 9. Joint Angle Control 2

### ✅ Example - Controlling Multiple Joints Simultaneously
This is an activity to control RaccoonBot's four joints simultaneously with a single command.  
If you input the target angles of each joint in the form of an array, RaccoonBot calculates the timing for all joints internally and moves to the precise pose.


### 🎯 Learning Objectives 
1. Understand how to control multiple joints simultaneously.
2. Accurately understand the order of angle values (Joints 1~4) within the parameters.  
3. Understand in what situations controlling multiple joints with a single command is effective.  
4. Perform practice setting reference poses like Home pose as an array.  


### ▶️ Activity Instructions 
1. Set to Angle Control Mode  
Set RaccoonBot to Angle Control Mode.  
In Angle Control Mode, the robot automatically moves based on the target angles of the four joints entered in the array.  

2. Set joint angles at once with an array  
The first pose controls joints simultaneously via the array [45, 0, -90, 0].  
The second pose creates another shape using the array [-45, -45, -90, 45].  
Finally, set the array [0, -10, -140, 60] to initialize RaccoonBot to the Home pose.  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Move Joints 1~4 to 45°, 0°, -90°, 0° respectively. Wait until all joints complete movement.
raccoon.degree_to(45, 0, -90, 0)

# Move Joints 1~4 to -45°, -45°, -90°, 45° respectively. Wait until all joints complete movement.
raccoon.degree_to(-45, -45, -90, 45)

# Move Joints 1~4 to -0, -10°, -140°, 60° (Home position) respectively. Wait until all joints complete movement.
raccoon.degree_to(0, -10, -140, 60)
```


### 🔍 Inquiry Activities 
1. Create new poses by making arrays of various poses yourself.

2. Compare the difference between moving joints individually and moving them simultaneously with an array.
3. Configure your own "Work Preparation Pose" based on the Home pose.
4. Think about the reasons and advantages of controlling multiple joints simultaneously.


### ⚠️ Caution
The motion range for each joint is as follows:  
Joint 1: -120º ~ +120º  
Joint 2: -90º ~ +30º  
Joint 3: -150º ~ 0º  
Joint 4: -105º ~ +105º


<br><br>


# 10. Joint Angle Control Speed

### ✅ Example - Comparing Joint Movements by Adjusting Angle Control Speed
This is an activity to directly verify the difference between joints moving quickly, normally, and slowly   
by utilizing RaccoonBot's "Angle Control Speed" function.

Angle control speed refers to the maximum movement speed (0~100) allowed when RaccoonBot moves to the target angle,  
and based on this value, RaccoonBot automatically calculates and moves at the optimal speed for each joint.  

Users can naturally learn the core concept of robot control, selecting slow speeds and high speeds according to the situation.


### 🎯 Learning Objectives 
1. Understand how angle control speed affects RaccoonBot's movement.

2. Compare the difference in movement speed by changing speed values.
3. Understand that even if the target angle is the same, the movement time varies depending on the speed setting.


### ▶️ Activity Instructions 
1. Set to Angle Control Mode  
Set RaccoonBot to Angle Control Mode.  

2. Move joints at default speed (70)  
Set angle control speed to 70 (default) and move joint angles to [45, 0, -90, 0].  
→ Confirm the natural movement at normal speed.  

3. Move quickly at maximum speed (100)  
This time, increase the angle control speed value to 100 and move joint angles to [-45, -45, -90, +45].  
→ Observe that as speed increases, movement time shortens and it moves quickly.  

4. Move slowly at low speed (25)  
Lower the speed to 25 and move joint angles to [0, -10, -140, +60].  
→ Confirm that the movement proceeds slowly.  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Move Joints 1~4 to 45°, 0°, -90°, 70° respectively at default speed of 70.
raccoon.degree_to(45, 0, -90, 0, 70)

# Move Joints 1~4 to 45°, 0°, -90°, 70° respectively at fast speed of 100.
raccoon.degree_to(-45, -45, -90, 45, 100)

# Move Joints 1~4 to 0°, -10°, -140°, 60° (Home position) respectively at slow speed of 25. Wait until all joints complete movement.
raccoon.degree_to(0, -10, -140, 60, 25)
```


### 🔍 Inquiry Activities 
1. Compare how angle control speed affects operation speed by changing speed values to various values like 20, 40, 90.  

2. Measure the time difference taken at speeds 25, 70, 100 when moving to the same target angle.  
3. Observe how joint shaking, vibration, and precision change when moving at fast speed versus slow speed.  


<br><br>


# 11. Save Joint Angles

### ✅ Example – Saving Joint Angles
This is an activity to read RaccoonBot's current joint angles in real-time to save the robot's current pose,  
and then move RaccoonBot back precisely to the saved pose.  

This function is very similar to RaccoonBot's unplugged Teaching & Playback method,  
and you can learn the method of robot control that remembers and reproduces the pose you created.


### 🎯 Learning Objectives 
1. Understand the process where the user manually creates and saves RaccoonBot's joint pose.

2. Understand the operating principle of saving current joint angles to variables and restoring them accurately.
3. Understand why Angle Control Mode is suitable for accurately reproducing target poses.
4. Understand the advantages and disadvantages of the Teaching & Playback method.


### ▶️ Activity Instructions 
1. Create RaccoonBot's pose directly  
Slowly move RaccoonBot's joints with both hands to create the desired pose.  
👉 Perform the action without running the code.  

2. Move to Zero Position (Reference Point Pose)
When the code runs:  
RaccoonBot's current joint angles are saved to the encoder variable and printed.  
Move to the reference point pose so you can compare and verify if it moves to the saved location.

3. Move to saved pose  
RaccoonBot switches to Angle Control Mode and moves to the joint angles saved in the encoder variable,  
accurately reproducing the pose the user initially created.


### 💻 Example Code
``` python
# Run the code after placing each joint of the robot arm in an arbitrary position.

from roboid import *

raccoon = Raccoon()

# 1) Teaching: Read current four joint angles and save to variable named encoder.
encoder = raccoon.encoder(-1) 
print("encoder:", encoder)

# Move to Zero Position (Reference Point Pose).
raccoon.degree_to(0, 0, 0, 0)

# 2) Playback (Restore): Move four joints to the angles saved in the Teaching step.
raccoon.degree_to(encoder[0], encoder[1], encoder[2], encoder[3])
```


### 🔍 Inquiry Activities 
1. Design poses by purpose such as "Greeting Pose", "Block Grabbing Pose", "Standby Pose", and record joint angles in a note.  

2. Move alternately between Home pose (e.g., [0, -10, -140, 60]) and the directly saved pose to observe the difference.
3. Think about why Teaching & Playback is used in actual industrial robots and discuss with friends.


<br><br>


# 12. End-Effector Control

### ✅ Example - Controlling Pick / Place Objects with Finger Gripper
RaccoonBot is equipped with a Finger Gripper as a basic End-Effector.  
This is an activity to understand the characteristics of basic Pick & Place factory automation operations using the Finger Gripper to Pick → Move → Place objects.  

The Finger Gripper is designed so that two gripper blades move simultaneously to stably grip small blocks, cubes, etc.  
You learn control to grip and move an object with the robot arm and place it at a desired location using Angle Control + End-Effector Control together.  


### 🎯 Learning Objectives 
1. Understand the operating principle (Grip / Release) of the Finger Gripper, the basic End-Effector.

2. Learn stable control methods by applying a 1-second wait after End-Effector operation.
3. Understand control characteristics when configuring Pick → Move → Place sequence with a robot arm.


### ▶️ Activity Instructions 
1. Pick object with End-Effector  
Close the Finger Gripper to grab the object.  

2. Place object with End-Effector  
Open the Finger Gripper to release the object.  

3. Pick object with End-Effector after moving robot arm  
Set joint angles to [0, 0, -90, 0] and wait until movement is complete.  
Perform the action of grabbing the object using the Finger Gripper.

4. Place object with End-Effector after moving robot arm  
Set joint angles to [0, -10, -140, 60] (Home pose) and wait until movement is complete.  
Perform the action of placing the object using the Finger Gripper.


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Close the Finger Gripper.
raccoon.close_gripper()
wait(1000)

# Open the Finger Gripper.
raccoon.open_gripper()
wait(1000)

# Move joints 1~4 to 0°, 0°, 90°, 0° respectively, then close the Finger Gripper.
raccoon.degree_to(0, 0, -90, 0)
raccoon.close_gripper()

# Move joints 1~4 to 0°, -10°, -140°, 60° (Home position) respectively, then open the Finger Gripper.
raccoon.degree_to(0, -10, -140, 60)
raccoon.open_gripper()
```


### 🔍 Inquiry Activities
1. Compare what difference occurs if you remove the wait (1 second) after Pick/Place.

2. Create various Pick & Place paths using different joint arrays.
3. Design a "Pick → Move → Place" motion yourself.
4. Compare with Pick & Place operations of industrial robots.


### ⚠️ Caution
The Finger Gripper may be damaged if excessive force is applied, so handle it carefully when moving the robot arm by hand.  
Heavy objects may not be gripped or may slip.  


<br><br>


# 13. End-Effector Lock - Horizontal

### ✅ Example - Controlling Joint Velocity while Locking End-Effector Horizontally
This is an activity to use RaccoonBot's End-Effector "Automatic Horizontal/Vertical Leveling Function"  
to check if Joint 4 automatically maintains a horizontal position when moving joints in Velocity Control Mode.  

The End-Effector Lock function is a useful feature that helps prevent tilting when the robot moves objects like blocks or cups,  
automatically adjusting Joint 4 to maintain a horizontal or vertical direction relative to the ground.  

You can understand RaccoonBot's "Automatic Horizontal/Vertical Leveling Function" by directly experimenting with the situation  
where "The joint pose changes, but the End-Effector direction does not change".


### 🎯 Learning Objectives 
1. Understand what role the End-Effector's "Automatic Horizontal/Vertical Leveling Function" plays.

2. Understand why Joint 4's velocity/angle commands are ignored when horizontal lock is activated.
3. Observe if the End-Effector always maintains horizontal even when moving multiple joints simultaneously.


### ▶️ Activity Instructions 
1. Set Velocity Control Mode  
Set RaccoonBot to Velocity Control Mode.  

2. Activate Horizontal Lock of End-Effector Automatic Horizontal/Vertical Leveling Function  
If you set the End-Effector Lock function to "Horizontal", Joint 4 is automatically controlled and always maintains a horizontal direction.  
In this state, speed input for Joint 4 is ignored.  

3. Rotate multiple joints simultaneously at +30 speed  
Give speed +30 to Joints 1, 2, 3 to rotate for 2 seconds.  
Observe if the End-Effector maintains horizontal without tilting while moving.  

4. Stop all joints  
Set all speeds to 0 to stop the joints.  

5. Rotate multiple joints simultaneously at -30 speed  
This time, give speed -30 to rotate in the opposite direction for 2 seconds.  
Observe the automatic correction of Joint 4 at this time as well.  

6. Stop all joints  
Set all speeds to 0 to stop the joints.  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Lock the Finger Gripper horizontally to the ground.
raccoon.lock_horz()

# Move joints 1~3 all at a speed of +30 for 2 seconds.
# At this time, Joint 4 maintains horizontal to the ground regardless of speed.
raccoon.velocity(-1, 30)
wait(2000)
raccoon.velocity(-1, 0)
wait(1000)

# Move joints 1~3 all at a speed of -30 for 2 seconds.
# At this time, Joint 4 maintains horizontal to the ground regardless of speed.
raccoon.velocity(-1, -30)
wait(2000)
raccoon.velocity(-1, 0)
wait(1000)
```


### 🔍 Inquiry Activities
1. Observe if the End-Effector still maintains horizontal when speeds for Joints 1, 2, 3 are set differently.

2. Compare the difference in response speed of horizontal maintenance by changing speed values to +10, +50, +80, etc.
3. Compare the movement of the robot arm's End-Effector with horizontal lock turned off/on.


### ⚠️ Caution
The Automatic Horizontal/Vertical Leveling Function is an auxiliary function,  
so the pose correction response speed for robot arm movements may be somewhat slow.
Use with caution in precise tasks.


<br><br>


# 14. End-Effector Lock - Vertical

### ✅ Example - Controlling Joint Angle while Locking End-Effector Vertically
This is an activity to use the Vertical Lock among RaccoonBot's End-Effector "Automatic Horizontal/Vertical Leveling Function"  
to check if the End-Effector always maintains a vertical direction to the ground even when moving joints in Angle Control Mode.  

If you use the Vertical Lock function, Joint 4 is automatically controlled,  
so you can always maintain objects that need to be held upright, such as cups, blocks, and sticks, in a vertical pose.  


### 🎯 Learning Objectives 
1. Understand what role the Vertical Lock plays among the End-Effector's "Automatic Horizontal/Vertical Leveling Function".

2. Understand why Joint 4's angle/velocity commands are ignored when vertical lock is activated.
3. Observe if the End-Effector always maintains vertical direction even when changing angle values of multiple joints.
4. Understand the process of returning the robot to the reference pose after experiment by initializing to Home pose at the end. 


### ▶️ Activity Instructions 
1. Set to Angle Control Mode  
Set RaccoonBot to Angle Control Mode.  

2. Turn on End-Effector Vertical Lock Function  
Set the End-Effector Lock function to "Vertical".  
RaccoonBot automatically adjusts to always maintain vertical to the ground.  
Therefore, the value for Joint 4 (last value) written in the subsequent angle arrays is actually ignored.  

3. Set each joint angle to [0, 30, -120, 0]  
Set each joint angle to [0, 30, -120, 0] to move to a new pose.  
Observe if the End-Effector maintains vertical direction while the arm pose changes significantly.  

4. Set each joint angle to various angles  
Move joints in the order [30, 0, -90, 0] -> [-30, -60, -30, 0].  
Check if the End-Effector still maintains a straight (vertical) state even as Joints 1, 2, 3 change and the arm direction varies.  

5. Initialize to Home Pose  
Finally, set each joint angle to [0, –10, –140, 60] (Home pose) to return RaccoonBot to the initial position.  
(It is good to develop a habit of always organizing to Home pose after the experiment is finished.)  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Lock the Finger Gripper vertically to the ground.
raccoon.lock_vert()

# Move joints 1~3 to 0°, 30°, -120° respectively.
# At this time, Joint 4 maintains vertical to the ground regardless of angle.
raccoon.degree_to(0, 30, -120, 0)

# Move joints 1~3 to 30°, 0°, -90° respectively.
# At this time, Joint 4 maintains vertical to the ground regardless of angle.
raccoon.degree_to(30, 0, -90, 0)

# Move joints 1~3 to -30°, -60°, -30° respectively.
# At this time, Joint 4 maintains vertical to the ground regardless of angle.
raccoon.degree_to(-30, -60, -30, 0)

# Home Position (Initial Pose)
raccoon.degree_to(0, -10, -140, 60)
```


### 🔍 Inquiry Activities 
1. Create various angle combinations and change values for Joints 1, 2, 3 to check if the End-Effector continues to maintain vertical direction.
2. Compare the difference in whether the End-Effector tilts / is fixed by comparing Vertical Lock function OFF/ON.
3. Move the robot arm's Finger Gripper to a range where it cannot maintain horizontal, and discuss why it should not be used that way.  


### ⚠️ Caution
The Automatic Horizontal/Vertical Leveling Function is an auxiliary function,  
so the pose correction response speed for robot arm movements may be somewhat slow.  
Use with caution in precise tasks.  


<br><br>


# 15. End-Effector Lock - Speed

### ✅ Example - Controlling Joint Velocity while Changing End-Effector Lock Mode
This is an activity to compare how the End-Effector reacts when moving joints in Velocity Control Mode  
while changing RaccoonBot's End-Effector Automatic Leveling function in the order of No Lock → Horizontal Lock → Vertical Lock.

When Horizontal or Vertical Lock is set, Joint 4 input (Velocity/Angle) is automatically ignored,  
and RaccoonBot's internal algorithm maintains the angle.


### 🎯 Learning Objectives 
1. Understand the difference in End-Effector Lock Modes (No Lock / Horizontal / Vertical).

2. Understand why Joint 4's velocity/angle commands are ignored in Lock Mode.
3. Observe the End-Effector being automatically corrected when moving multiple joints simultaneously.
4. Think about how these functions are used in automation environments requiring End-Effector stability.


### ▶️ Activity Instructions 
1. Set to Velocity Control Mode  
Set RaccoonBot to Velocity Control Mode.  

2. Set End-Effector Lock "No Lock"  
The End-Effector is in a state where it moves completely freely.  
Give speed +30 to all Joints 1, 2, 3, 4 to rotate for 2 seconds and check the appearance of the End-Effector naturally tilting. 

3. Set End-Effector Horizontal Lock  
Automatically maintain the End-Effector in a horizontal direction to the ground.    
Give speed -30 to all Joints 1, 2, 3, 4 to rotate for 2 seconds and check if the End-Effector keeps maintaining horizontal.  
At this time, Joint 4 input is automatically ignored.

4. Set End-Effector Vertical Lock  
Automatically maintain the End-Effector in a vertical direction.  
Move Joint 1 at -30 and Joints 2, 3 at +30 speed, and check if the End-Effector maintains vertical without tilting.  
At this time, Joint 4 input is automatically ignored.  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Move joints 1~4 at a speed of +30 for 2 seconds.
raccoon.velocity(30, 30, 30, 30)
wait(2000)
raccoon.velocity(0, 0, 0, 0)
wait(1000)

# Lock the Finger Gripper horizontally.
raccoon.lock_horz()

# Move joints 1~3 at a speed of -30 for 2 seconds.
# At this time, Joint 4 maintains horizontal to the ground regardless of speed.
raccoon.velocity(-30, -30, -30, -30)
wait(2000)
raccoon.velocity(0, 0, 0, 0)
wait(1000)

# Lock the Finger Gripper vertically.
raccoon.lock_vert()

# Move joints 1~3 at speeds of -30, 30, 30 respectively for 2 seconds.
raccoon.velocity(-30, 30, 30, 30)
wait(2000)
raccoon.velocity(0, 0, 0, 0)
wait(1000)
```

### 🔍 Inquiry Activities
1. Input different speeds for Joints 1, 2, 3 and check if the End-Effector maintains a constant direction in Lock Mode.

2. Observe how much the object being held tilts compared to the End-Effector Lock "No Lock" state.
3. Compare the difference in automatically corrected movements during Horizontal vs Vertical Lock.


### ⚠️ Caution
The Automatic Horizontal/Vertical Leveling Function is an auxiliary function,  
so the pose correction response speed for robot arm movements may be somewhat slow.  
Use with caution in precise tasks. 


<br><br>


# 16. End-Effector Lock - Angle

### ✅ Example - Controlling Joint Angle while Changing End-Effector Lock Mode
This is an activity to compare how the End-Effector is automatically corrected in Angle Control Mode  
by applying RaccoonBot's End-Effector Leveling function in the order of No Lock → Horizontal → Vertical.  

If you do not lock the End-Effector, Joint 4 moves exactly as the angle specified by the user,  
but if you activate Horizontal or Vertical Lock, Joint 4 input (Velocity/Angle) is automatically ignored  
and RaccoonBot's internal algorithm automatically adjusts so the End-Effector does not tilt.  


### 🎯 Learning Objectives 
1. Understand the operating principle of End-Effector Lock Modes (No Lock / Horizontal / Vertical).

2. Understand why Joint 4 input is ignored in Angle Control Mode.
3. Compare how the End-Effector's pose changes depending on the "Lock Mode" even with the same joint angle.


### ▶️ Activity Instructions 
1. Set to Angle Control Mode  
Set RaccoonBot to Angle Control Mode.  
Set Angle Control Speed to 50 so it moves at a constant speed.  

2. Move joints in End-Effector Lock "No Lock" state  
The End-Effector rotates directly according to user input.  
Set each joint to [0, 0, -90, 45] to check if Joint 4 actually moves to +45°.  

3. Apply End-Effector Horizontal Lock  
Joint 4 is automatically controlled and always maintains horizontal to the ground.  
Move each joint in the order [0, 0, -90, 0] → [0, -30, -100, 0] and check if the End-Effector maintains a horizontal direction relative to the ground.

4. Apply End-Effector Vertical Lock  
Joint 4 is automatically controlled and always maintains vertical to the ground.  
Move each joint in the order [0, 0, -90, 0] → [0, -30, -100, 0] and check if the End-Effector maintains a vertical direction relative to the ground.


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Set angle control speed to 50.
speed = 50

# Move joints 1~4 to 0°, 0°, -90°, 45° respectively.
raccoon.degree_to(0, 0, -90, 45, speed)

# Lock the Finger Gripper horizontally.
raccoon.lock_horz()

# Move joints 1~3 to 0°, 0°, -90° respectively.
# At this time, Joint 4 maintains horizontal to the ground regardless of angle.
raccoon.degree_to(0, 0, -90, 0, speed)

# Move joints 1~3 to 0°, -30°, -100° respectively.
# At this time, Joint 4 maintains horizontal to the ground regardless of angle.
raccoon.degree_to(0, -30, -100, 0, speed)

# Lock the Finger Gripper vertically.
raccoon.lock_vert()

# Move joints 1~3 to 0°, 0°, -90° respectively.
# At this time, Joint 4 maintains vertical to the ground regardless of angle.
raccoon.degree_to(0, 0, -90, 0, speed)

# Move joints 1~3 to 0°, -30°, -100° respectively.
# At this time, Joint 4 maintains vertical to the ground regardless of angle.
raccoon.degree_to(0, -30, -100, 0, speed)
```


### 🔍 Inquiry Activities 
1. Compare how the End-Effector direction changes depending on Lock Mode even with the same angle movement.

2. Check how the End-Effector automatically adjusts its angle when switching Horizontal Lock ↔ Vertical Lock.
3. Compare End-Effector movement according to Angle Control Speed during Horizontal/Vertical Lock.


### ⚠️ Caution
The Automatic Horizontal/Vertical Leveling Function is an auxiliary function,  
so the pose correction response speed for robot arm movements may be somewhat slow.  
Use with caution in precise tasks. 


<br><br>


# 17. Buzzer - Note Control

### ✅ Example – Playing Piano Notes (C4~G4) with Buzzer
This is an activity to play desired notes using RaccoonBot's buzzer.  
You can play various notes corresponding to the 88 piano keys.  

We will play the five representative notes of the scale, Do(C4) → Re(D4) → Mi(E4) → Fa(F4) → Sol(G4),  
for 0.5 seconds each in order to understand RaccoonBot's note playback function.  


### 🎯 Learning Objectives 
1. Understand how to play specific notes using RaccoonBot's buzzer (note) function.
2. Understand the connection relationship between piano 88 key numbers and actual scales (C4, D4, etc.).
3. Learn the flow of "Play note → Wait → Play next note" by playing multiple notes sequentially.


### ▶️ Activity Instructions 
1. Play 5 notes from Do(C4) to Sol(G4)  
Input the note ID in the parameter to play that note immediately.  
Play each note for 0.5 seconds, then move to the next note.

2. Turn off sound after playing all notes  
Input "OFF" in the parameter to stop sound playback.


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Play each sound for 0.5 seconds.
raccoon.note("C4") # Do
wait(500)
raccoon.note("D4") # Re
wait(500)
raccoon.note("E4") # Mi
wait(500)
raccoon.note("F4") # Fa
wait(500)
raccoon.note("G4") # Sol
wait(500)
raccoon.note("OFF") # Turn off sound
wait(500)
```


### 🔍 Inquiry Activities
1. Play an octave from Do(C4) to Do(C5) yourself.

2. Experiment with rhythm by changing note playback time to 0.2 seconds, 1 second, etc.
3. Explore various tone changes by inputting note values A0~C8 (Piano 88 keys). 


<br><br>


# 18. Buzzer - Melody Control

### ✅ Example – Playing Built-in Melodies while Moving Joints
RaccoonBot can play several built-in melodies as well as the buzzer.  
While moving joints 1 → 2 → 3 → 4 in order, play a different built-in melody each time a joint moves.  

You can directly experiment with the robot control method linking joint movement and melody playback.  


### 🎯 Learning Objectives 
1. Understand how to play RaccoonBot's built-in melodies.

2. Learn the flow of Move joint by specific angle → Action complete → Play melody.
3. Be able to configure richer actions by combining "Angle Control + Sound Event".


### ▶️ Activity Instructions 
1. Move Joints 1~4 by +20° in order and play melody  
Proceeds in the following order.  
Joint 1: Move +20° → Play BEEP melody  
Joint 2: Move +20° → Play SIREN melody  
Joint 3: Move +20° → Play ENGINE melody  
Joint 4: Move +20° → Play GOOD JOB melody  

2. Check matching of joint movement and melody  
Since a different melody rings each time a joint moves,  
the user can easily understand the connection pattern of "Action → Sound".


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Move Joint 1 by 20°, then play BEEP sound.
raccoon.degree_by(1, 20)
raccoon.sound_until_done("BEEP")

# Move Joint 2 by 20°, then play SIREN sound.
raccoon.degree_by(2, 20)
raccoon.sound_until_done("SIREN")

# Move Joint 3 by 20°, then play ENGINE sound.
raccoon.degree_by(3, 20)
raccoon.sound_until_done("ENGINE")

# Move Joint 4 by 20°, then play GOOD JOB sound.
raccoon.degree_by(4, 20)
raccoon.sound_until_done("GOOD JOB")
```


### 🔍 Inquiry Activities 
1. Create a new pattern by changing the melody number played for each joint.

2. Experiment with various action-sound links by changing joint movement amount to 10°, 30°, etc.
3. Understand the feedback effect sound can provide by comparing with performing actions without melody.


<br><br>


# 19. Button Input Control

### ✅ Example – Controlling RaccoonBot Using Buttons as Input Devices
This is an activity to utilize the TEACH / PLAY / DELETE buttons on RaccoonBot's body as input devices,  
executing different functions each time a button is pressed.

Each button handles the following functions.  
- TEACH Button → Toggle Finger Gripper Grip/Release  
- PLAY Button → Play Buzzer (Beep) sound  
- DELETE Button → Initialize joint pose to Zero Position
<br>
(Function to detect POWER button input is not provided.)

### 🎯 Learning Objectives 
1. Understand how to process RaccoonBot's button input events.

2. Learn the structure of executing different robot functions when clicking buttons.
3. Understand state-based control flow using the gripperFlag variable.


### ▶️ Activity Instructions 
1. Initial Setup of RaccoonBot  
Set to Angle Control Mode and initialize the gripperFlag value.  

2. Control Finger Gripper with TEACH Button  
Alternately perform Grip/Release each time the TEACH button is pressed.  
gripperFlag = 0 → Grip  
gripperFlag = 1 → Release  
You can directly check the object Pick/Place toggle structure.  

3. Play Sound with PLAY Button  
Play BEEP sound.  

4. Move to Zero Position with DELETE Button  
Initialize RaccoonBot to Zero Position.


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

gripperFlag = 0

while True:
    # If Teach button is clicked
    if raccoon.teach_clicked():  
        if gripperFlag == 0:  # If gripperFlag value is 0
            raccoon.close_gripper()  # Gripper Grip
            gripperFlag = 1
        else:  # If gripperFlag value is 1
            raccoon.open_gripper()  # Gripper Release
            gripperFlag = 0
    # If Play button is clicked
    elif raccoon.playback_clicked():  
        raccoon.sound("BEEP")  # Play BEEP sound
    # If Delete button is clicked
    elif raccoon.delete_clicked():  
        raccoon.degree_to(0, 0, 0, 0)  # Move to Zero Position (Reference Point Pose)
```


### 🔍 Inquiry Activities 
1. Change the function of each button  
(Example: Reconfigure functions yourself such as controlling gripper with PLAY button, playing sound with TEACH button)

2. Experiment with behavior when two buttons are pressed simultaneously


<br><br>


# 20. Internal Sensors

### ✅ Example – Checking RaccoonBot Internal Sensors (Signal Strength / Battery Voltage)
This is an activity to read sensor values included inside RaccoonBot to monitor Bluetooth signal strength (dBm) and battery state in real-time.  
The process of reading and interpreting sensor data is a very important basic ability to grasp the robot status.  

- Signal Strength : Displays Bluetooth connection quality between RaccoonBot and dongle (or connected device) in dBm.  

- Battery State: Displays current battery state. (0: empty, 1: low, 2: normal)


### 🎯 Learning Objectives 
1. Understand how to read RaccoonBot's internal sensors (signal strength, battery state).

2. Learn how to monitor sensor values in real-time using a while loop.
3. Understand the meaning of each sensor value unit (dBm) and utilize it for robot status check.  


### ▶️ Activity Instructions 
1. Run Code  
When the code runs, Signal Strength (dBm) and Battery Voltage (Volt) are periodically printed to the console.  

2. Move RaccoonBot Position  
Move RaccoonBot closer/further from the dongle (or connected device) and check how the signal strength value changes.  

3. Observe Battery State Change  
Examine how the battery state changes during charging / after use / during long-time operation.  

4. Sensor Data Reading Practice  
Confirm together what the unit of signal strength value (dBm) means.


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

while True:
    # Get signal strength value and battery state and print.
    signal = raccoon.signal_strength()
    battery = raccoon.battery_state()

    print(f"Signal Strength: {signal} [dBm] | Battery State: {battery} (0: empty, 1: low, 2: normal)")  
    wait(100)
```


### 🔍 Inquiry Activities 
1. Record Signal Strength Value  
Record signal strength while changing locations and compare where it is strongest and weakest.
2. Understand Sensor Units  
Find and summarize data on why dBm (decibel-milliwatts) values are negative and what they mean.  


<br><br>


# 21. XYZ Coordinate Movement 1

### ✅ Example - Moving to XYZ Coordinates
This is an activity using RaccoonBot's "Move to XYZ Coordinates" function to move the robot arm  
from the origin to the (x, y, z) position based on RaccoonBot's wrist (Joint 4 origin).  

When XYZ coordinates are input, RaccoonBot uses an internal algorithm to automatically calculate the joint angles to reach that position and moves.  
This function can only be used in Angle Control Mode.  

※ Inputtable Coordinate Range   
x: -20 cm ~ 20 cm  
y: -10 cm ~ 20 cm  
z: 0 cm ~ 28 cm    

If the input XYZ coordinates are outside RaccoonBot's workspace, the corresponding action is automatically ignored.

### 🎯 Learning Objectives 
1. Understand the XYZ coordinate system based on RaccoonBot's wrist.

2. Experience the process where the robot automatically calculates joint angles and moves with just coordinate input.
3. Change z (height) and observe RaccoonBot moving up and down.
4. Experience the basic concept of Inverse Kinematics where the robot calculates joint angles itself to move to the location when desired XYZ (coordinates) are input.


### ▶️ Activity Instructions 
Move RaccoonBot's arm in the following order and observe how the arm moves.
1. (10, 10, 5) : Move to the front right area at a low height.

2. (10, 10, 10) : Confirm the "Lift Up" action by increasing only z at the same x, y position.
3. (10, 10, 15) : Move to a higher position and experience movement in 3D space.


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Robot arm moves to input coordinates (x: 10cm, y: 10cm, z: 5cm).
raccoon.move_to(10, 10, 5)

# Robot arm moves to input coordinates (x: 10cm, y: 10cm, z: 10cm).
raccoon.move_to(10, 10, 10)

# Robot arm moves to input coordinates (x: 10cm, y: 10cm, z: 15cm).
raccoon.move_to(10, 10, 15)
```


### 🔍 Inquiry Activities 
1. Change only z value (Example: 5 → 20 → 2)  
Observe the change in arm movement according to height.

2. Check workspace by moving x, y left/right, front/back  
Example: (-15, 12, 8)
3. Check what happens if you go out of the workspace  
(Example: input z = 30 → Do not move and skip the corresponding input)
4. Research and summarize the concepts of Inverse Kinematics and Forward Kinematics


### ➡️ Learn More  
If you want to know more about RaccoonBot's workspace, you can check the link below.  
[**RaccoonBot Workspace**](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/Hardware-Description#workspace)  

If you want to know more about RaccoonBot's coordinate system, you can check the link below.  
[**RaccoonBot Coordinate System**](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/Hardware-Description#base-coordinate-system)  

If you want to know more about Inverse Kinematics and Forward Kinematics, you can check the link below.  
[**Inverse Kinematics and Forward Kinematics**](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/4DoF-Kinematics)  


<br><br>



# 22. XYZ Coordinate Movement 2

### ✅ Example - Moving Objects with XYZ Coordinate Movement
This is an activity to move objects by moving the robot arm from the origin to (x, y, z) position  
using RaccoonBot's "Move to XYZ Coordinates" function and "End-Effector Lock".  

When XYZ coordinates are input, RaccoonBot uses an internal algorithm to automatically calculate the joint angles to reach that position and moves.  
This function can only be used in Angle Control Mode.  

※ Inputtable Coordinate Range   
x: -20 cm ~ 20 cm  
y: -10 cm ~ 20 cm  
z: 0 cm ~ 28 cm    

### ⚠️ Caution  
Since the input XYZ coordinates are based on the robot arm's wrist (Joint 4 origin),  
if you input the location of the object directly as the XYZ coordinate value, the End-Effector may collide with the object.  

You must set appropriate XYZ coordinates considering the length of the attached End-Effector.


### 🎯 Learning Objectives 
1. Understand the XYZ coordinate system based on RaccoonBot's End-Effector.

2. Configure a simple task sequence by combining Finger Gripper operation (Grip/Release) and coordinate movement.
3. Observe the action of lifting an object by changing only the z value (height) at the same (x, y) position.
4. Learn the concept that the robot arm (gripper) is an End-Effector that performs actual work.


### ▶️ Activity Instructions 
1. Set End-Effector Horizontal Lock  
Lock the End-Effector horizontally to the ground to stably grip the object.

2. Move robot arm to position to grab object  
Move the robot arm to xyz coordinates (10cm, 10cm, 3cm) to move to the location where the object is.

3. Pick object with End-Effector  
Close the Finger Gripper to grab the object.  

4. Lift robot arm  
Move the robot arm to xyz coordinates (0cm, 10cm, 15cm) to lift the object.  

5. Move robot arm to position to place object  
Move the robot arm to xyz coordinates (-10cm, 10cm, 3cm) to move to the location to place the object.  

6. Place object with End-Effector  
Open the Finger Gripper to release the object.  


### 💻 Example Code
``` python
from roboid import *

raccoon = Raccoon()

# Lock the Finger Gripper horizontally to the ground.
raccoon.lock_horz()

# Robot arm moves to input coordinates (x: 10cm, y: 10cm, z: 3cm).
raccoon.move_to(10, 10, 3)

# Close the Finger Gripper to grab the object.
raccoon.close_gripper() 

# Robot arm moves to input coordinates (x: 0cm, y: 10cm, z: 15cm).
raccoon.move_to(0, 10, 15)

# Robot arm moves to input coordinates (x: -10cm, y: 10cm, z: 3cm).
raccoon.move_to(-10, 10, 3)

# Open the Finger Gripper to release the object.
raccoon.open_gripper() 
```


### 🔍 Inquiry Activities 
1. Compare Joint Angle Changes  
Print and check the joint angles of the robot arm each time it moves to each xyz coordinate.  
Observe which joint moves more as the z value increases.  

2. Think about safe working height  
Think about whether xyz coordinates (10, 10, 3) are too low and might collide with the floor or object,
and what task xyz coordinates (0, 10, 15) are suitable for.

3. Get a feel for the workspace by changing coordinates  
Slightly change x or y values to get a sense of where the range (workspace) the robot can extend its arm to roughly is.


### ➡️ Learn More  
If you want to know more about RaccoonBot's workspace, you can check the link below.  
[**RaccoonBot Workspace**](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/Hardware-Description#workspace)  

If you want to know more about RaccoonBot's coordinate system, you can check the link below.  
[**RaccoonBot Coordinate System**](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/Hardware-Description#base-coordinate-system)  

If you want to know more about Inverse Kinematics and Forward Kinematics, you can check the link below.  
[**Inverse Kinematics and Forward Kinematics**](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/4DoF-Kinematics)  


<br><br>