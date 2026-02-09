### [Before You Start](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/before-you-start)

### [Python Installation Guide for Beginners](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/python-installation-guide-for-beginners)

### [Hardware Description](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/hardware-description)

<br>

# [Creation and Disposal](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/creation-and-disposal)

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/creation-and-disposal#raccoonbot-creation">
            RaccoonBot Creation
        </a>
    </summary>

- [Raccoon](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/creation-and-disposal#raccoon)
- [Raccoon(index)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/creation-and-disposal#raccoonindex)
- [Raccoon(port_name)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/creation-and-disposal#raccoonport_name)
- [Raccoon(index, port_name)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/creation-and-disposal#raccoonindex-port_name)

</details>

<details>
    <summary>
        <a href = "https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/creation-and-disposal#raccoonbot-disposal">
        RaccoonBot Disposal
    </summary>

- [dispose()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/creation-and-disposal#dispose)
- [reset()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/creation-and-disposal#reset)

</details>

<br>

# [Joint Control](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control)

<details>
    <summary><a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#set-joint-velocity">Set Joint Velocity</a></summary>

- [velocity(joint, value)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#velocityjoint-value)
- [velocity(joint1, joint2, joint3, joint4)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#velocityjoint1-joint2-joint3-joint4)

</details>

<details>
    <summary><a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#set-joint-angle">Set Joint Angle</a></summary>

- [degree_to(joint, value, speed)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#degree_tojoint-value-speed)
- [degree_to(joint1, joint2, joint3, joint4, speed)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#degree_tojoint1-joint2-joint3-joint4-speed)
- [degree_by(joint, value, speed)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#degree_byjoint-value-speed)
- [degree_by(joint1, joint2, joint3, joint4, speed)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#degree_byjoint1-joint2-joint3-joint4-speed)
- [set_degree(joint, value, speed)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#set_degreejoint-value-speed)
- [set_degree(joint1, joint2, joint3, joint4, speed)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#set_degreejoint1-joint2-joint3-joint4-speed)

</details>

<details>
    <summary><a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#stop-joint">Stop Joint</a></summary>

- [stop()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/joint-control#stop)

</details>

<br>

# [Coordinates and Kinematics](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics)

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics#coordinate-control">
            Coordinate Control
        </a>
    </summary>

- [can_move_to(x, y, z)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics#can_move_tox-y-z)
- [can_move_by(dx, dy, dz)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics#can_move_bydx-dy-dz)
- [move_to(x, y, z, speed)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics#move_tox-y-z-speed)
- [move_by(dx, dy, dz, speed)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics#move_bydx-dy-dz-speed)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics#forward-kinematics">
            Forward Kinematics
        </a>
    </summary>

- [deg_to_xyz(deg1, deg2, deg3, deg4, length)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics#deg_to_xyzdeg1-deg2-deg3-deg4-length)
- [xyz(length)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics#xyzlength)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics#inverse-kinematics">
            Inverse Kinematics
        </a>
    </summary>

- [xyz_to_deg(x, y, z)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/coordinates-and-kinematics#xyz_to_degx-y-z)

</details>

<br>

# [End-Effector](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/end%E2%80%90effector)

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/end%E2%80%90effector#lock-end-effector">
            Lock End-Effector
        </a>
    </summary>

- [lock_horz()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/end%E2%80%90effector#lock_horz)
- [lock_vert()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/end%E2%80%90effector#lock_vert)
- [unlock()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/end%E2%80%90effector#unlock)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/end%E2%80%90effector#control-end-effector">
            Control End-Effector
        </a>
    </summary>

- [open_gripper()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/end%E2%80%90effector#open_gripper)
- [close_gripper()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/end%E2%80%90effector#close_gripper)

</details>

<br>

# [Sound](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound)

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#frequency-control">
            Frequency Control
        </a>
    </summary>

- [tempo(bpm)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#tempobpm)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#note-control">
            NOTE Control
        </a>
    </summary>

- [note(pitch)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#notepitch)
- [note(pitch, beats)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#notepitch-beats)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#melody-control">
            Melody Control
        </a>
    </summary>

- [sound(sound_id)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#soundsound_id)
- [sound(sound_id, repeat)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#soundsound_id-repeat)
- [sound_until_done(sound_id)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#sound_until_donesound_id)
- [sound_until_done(sound_id, repeat)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#sound_until_donesound_id-repeat)
- [beep()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sound#beep)

</details>

<br>

# [Sensors](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sensors)

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sensors#joint-encoder-values">
            Joint Encoder Values
        </a>
    </summary>

- [encoder(joint)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sensors#encoderjoint)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sensors#signal-strength-value">
            Signal Strength Value
        </a>
    </summary>

- [signal_strength()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sensors#signal_strength)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sensors#battery-charge-state">
            Battery, Charge State
        </a>
    </summary>

- [battery_state()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sensors#battery_state)
- [charge_state()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/sensors#charge_state)

</details>

<br>

# [Buttons](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons)

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#teach-button">
            Teach Button
        </a>
    </summary>

- [teach_button()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#teach_button)
- [teach_clicked()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#teach_clicked)
- [teach_long_pressed()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#teach_long_pressed)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#play-button">
            Play Button
        </a>
    </summary>

- [playback_button()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#playback_button)
- [playback_clicked()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#playback_clicked)
- [playback_long_pressed()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#playback_long_pressed)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#delete-button">
            Delete Button
        </a>
    </summary>

- [delete_button()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#delete_button)
- [delete_clicked()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#delete_clicked)
- [delete_long_pressed()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/buttons#delete_long_pressed)

</details>

<br>

# [Global Functions](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions)

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#disposal-parallel-operation-port-output-callback-functions">
            Disposal, Parallel Execution, Serial Port Output, Callback Functions
        </a>
    </summary>

- [dispose()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#dispose)
- [parallel(function1, function2, ...)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#parallelfunction1-function2-)
- [parallel((function1, args1), (function2, args2), ...)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#parallelfunction1-args1-function2-args2-)
- [scan()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#scan)
- [set_executable(execute)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#set_executableexecute)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#wait-functions">
            Wait Functions
        </a>
    </summary>

- [wait(milliseconds)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#waitmilliseconds)
- [wait_until(evaluate)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#wait_untilevaluate)
- [wait_until(evaluate, args)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#wait_untilevaluate-args)
- [wait_until_ready()](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#wait_until_ready)

</details>

<details>
    <summary>
        <a href="https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#condition-functions">
            Condition Functions
        </a>
    </summary>

- [when_do(when, do)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#when_dowhen-do)
- [when_do(when, do, args)](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/global-functions#when_dowhen-do-args)

</details>

<br>

# [API Usage Examples](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples)

[1. Check Joint Range](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#1-check-joint-range)

[2. Joint Control Mode](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#2-joint-control-mode)

[3. Joint Base Position](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#3-joint-base-position)

[4. Joint Velocity Control 1](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#4-joint-velocity-control-1)

[5. Joint Velocity Control 2](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#5-joint-velocity-control-2)

[6. Joint Acceleration/Deceleration Control 1](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#6-joint-accelerationdeceleration-control-1)

[7. Joint Acceleration/Deceleration Control 2](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#7-joint-accelerationdeceleration-control-2)

[8. Joint Angle Control 1](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#8-joint-angle-control-1)

[9. Joint Angle Control 2](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#9-joint-angle-control-2)

[10. Joint Angle Control Speed](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#10-joint-angle-control-speed)

[11. Save Joint Angles](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#11-save-joint-angles)

[12. End-Effector Control](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#12-end-effector-control)

[13. End-Effector Lock - Horizontal](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#13-end-effector-lock---horizontal)

[14. End-Effector Lock - Vertical](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#14-end-effector-lock---vertical)

[15. End-Effector Lock - Speed](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#15-end-effector-lock---speed)

[16. End-Effector Lock - Angle](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#16-end-effector-lock---angle)

[17. Buzzer - Note Control](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#17-buzzer---note-control)

[18. Buzzer - Melody Control](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#18-buzzer---melody-control)

[19. Button Input Control](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#19-button-input-control)

[20. Internal Sensors](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#20-internal-sensors)

[21. XYZ Coordinate Movement 1](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#21-xyz-coordinate-movement-1)

[22. XYZ Coordinate Movement 2](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/api-usage-examples#22-xyz-coordinate-movement-2)
