#### Table of Contents

[Lock End-Effector](#lock-end-effector)<br>
[Control End-Effector](#control-end-effector)

<br>

This document explains how to control the `Finger Gripper`, which is the default End-Effector of the RaccoonBot.<br>
The same methods can be applied to other types of grippers.

<br>

# Lock End-Effector

## lock_horz()

Locks the finger gripper so that it is horizontal to the ground.<br>
Joint 4 cannot be controlled until the lock is released.<br>
The lock can be released using [`unlock()`](#unlock).<br>

### Code

```python
from roboid import *

raccoon = Raccoon()

# Locks the finger gripper horizontally.
raccoon.lock_horz()
```

---

<br><br>

## lock_vert()

Locks the finger gripper so that it is vertical to the ground.<br>
Joint 4 cannot be controlled until the lock is released.<br>
The lock can be released using [`unlock()`](#unlock).<br>

### Code

```python
from roboid import *

raccoon = Raccoon()

# Locks the finger gripper vertically.
raccoon.lock_vert()
```

---

<br><br>

## unlock()

Releases the gripper lock.<br>

### Code

```python
from roboid import *

raccoon = Raccoon()

# Locks the finger gripper vertically.
raccoon.lock_vert()
# Releases the finger gripper lock.
raccoon.unlock()
```

---

<br><br><br><br>

---

---

<br><br><br><br>

# Control End-Effector

## open_gripper()

Opens the finger gripper of the RaccoonBot.<br>
It can only be opened if the finger gripper is currently closed.

### Code

```python
from roboid import *

raccoon = Raccoon()

# Opens the finger gripper.
raccoon.open_gripper()
```

---

<br><br>

## close_gripper()

Closes the finger gripper of the RaccoonBot.<br>
It can only be closed if the finger gripper is currently open.

### Code

```python
from roboid import *

raccoon = Raccoon()

# Closes the finger gripper.
raccoon.close_gripper()
```

---

<br><br>
