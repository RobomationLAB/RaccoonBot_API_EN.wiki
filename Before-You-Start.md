This document is the RaccoonBot Python API manual for **users who have completed the Python development environment setup and are ready for development**.

[Python Installation Guide for Beginners](https://github.com/RobomationLAB/RaccoonBot_API_EN/wiki/python-installation-guide-for-beginners)

**What is an API?**<br>

API stands for Application Programming Interface.  
In the context of APIs, the word "application" refers to any software with a unique function.  
An interface can be thought of as a service contract between two applications.  
This contract defines how the two applications communicate with each other using requests and responses.  
API documentation contains information on how developers structure these requests and responses.  

To begin programming Robomation's RaccoonBot, you need to install the package in Python.

<br>

### 1. Package Installation
Install the `roboid` package by entering `pip install -U roboid` in the terminal window.

- For Mac, install the `roboid` package by entering `pip3 install -U roboid`.

Once the `roboid` package installation is complete, you are ready to use RaccoonBot.

To program RaccoonBot using Python, activate the `roboid` package by entering the following in the first line of your python file:
```python
from roboid import *
```

<br>


### 2. Connecting Robot and Computer
Connect the "USB to BLE Dongle" to your computer.

- When the USB to BLE Dongle is connected to the computer, the blue light flashes slowly.

    If the indicator light is not blue,

    - Poor contact: Try pressing the USB to BLE Dongle slightly to broaden the contact surface.
    - Port issue: It may be a problem with the PC port, so try connecting to a different port.
    - Try replacing the USB to BLE Dongle.

After turning on the power switch of the RaccoonBot, place it close to the USB to BLE Dongle.

- When the RaccoonBot is turned on and placed near the USB to BLE Dongle, a beep sounds, and the lights on both the robot and the USB to BLE Dongle will either stay blue or flash rapidly.

    - If no sound occurs, check if the robot's battery is sufficient. (Charge it if the battery is low.)

<br>

**[ Simple Glossary ]**
| Term | Meaning |
| --- | --- |
| Instance | Object declaration to use the Raccoon class |
| Parameter | Variables used within a function or method |
| Return | The value returned by a function after execution, passed back to where the function was called |