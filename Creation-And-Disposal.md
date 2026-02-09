#### Table of Contents

[Creation](#raccoonbot-creation)
<br>
[Disposal](#raccoonbot-disposal)

<br>

To program the RaccoonBot using Python, you must first connect the PC and the RaccoonBot using a Raccoon instance.

This document explains how to create and dispose of a Raccoon instance in a Python environment.

<br>

# RaccoonBot Creation

## Raccoon()

Creates a Raccoon instance and establishes a communication connection with the RaccoonBot hardware.

This is equivalent to calling Raccoon(0).

### Return Value

Reference to the Raccoon instance

### Code

```python
from roboid import *

raccoon = Raccoon()
# Calls the constructor of the Raccoon class to initialize communication with the robot.
```

---

<br><br>

## Raccoon(index)

Creates a Raccoon instance and establishes a communication connection with the hardware RaccoonBot.
<br>Sets the `index` to indicate which RaccoonBot it is.
If the indices are the same, they refer to the same RaccoonBot.

### Parameters

| Parameter | Range                  | Dimension |
| --------- | ---------------------- | --------- |
| index     | (Integer 0 or greater) | -         |

### Return Value

Reference to the Raccoon instance

### Code

```python
from roboid import *

raccoon1 = Raccoon(0)
raccoon2 = Raccoon(1)
# Calls the constructor of the Raccoon class to initialize communication with each robot.
```

---

<br><br>

## Raccoon(port_name)

Creates a Raccoon instance and establishes a communication connection with the hardware RaccoonBot through the serial port specified by `port_name`.
<br>
This is equivalent to calling Raccoon(0, port_name).

### Parameters

| Parameter | Description               |
| --------- | ------------------------- |
| port_name | Serial port name (String) |

### Return Value

Reference to the Raccoon instance

### Code

```python
from roboid import *

raccoon = Raccoon('COM52')
# Calls the constructor of the Raccoon class to initialize communication through 'COM52'.
```

---

<br><br>

## Raccoon(index, port_name)

Creates a Raccoon instance and establishes a communication connection with the hardware RaccoonBot through the serial port specified by `port_name`.
<br>
Sets the `index` to indicate which RaccoonBot it is.
If the indices are the same, they refer to the same RaccoonBot.

### Parameters

| Parameter | Description                             | Range                  | Dimension |
| --------- | --------------------------------------- | ---------------------- | --------- |
| index     | Index indicating which RaccoonBot it is | (Integer 0 or greater) | -         |
| port_name | Serial port name (String)               | -                      |

### Return Value

Reference to the Raccoon instance

### Code

```python
from roboid import *

raccoon1 = Raccoon(0,'COM52')
raccoon2 = Raccoon(1,'COM53')
# Calls the constructor of the Raccoon class to initialize communication through 'COM52' and 'COM53'.
```

---

<br><br><br><br>

---

---

<br><br><br><br>

# RaccoonBot Disposal

## dispose()

Resets the state of the RaccoonBot and disconnects the communication.

### Code

```python
from roboid import *

raccoon = Raccoon()

raccoon.dispose()    # Disconnects the RaccoonBot.
```

---

<br><br>

## reset()

Resets the state of the RaccoonBot.

### Code

```python
from roboid import *

raccoon = Raccoon()

raccoon.reset()    # Resets the RaccoonBot.

```

---
