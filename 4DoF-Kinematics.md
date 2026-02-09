#### Table of Contents

[4DoF Kinematics](#4dof-kinematics)<br>
[Forward Kinematics](#forward-kinematics)<br>
[Inverse Kinematics](#inverse-kinematics)<br>

This document explains the Forward Kinematics and Inverse Kinematics used to control a 4DoF (4 Degrees of Freedom) robot arm.

<br>

# 4DoF Kinematics

Kinematics is the study of the relationship between a robot's joint coordinates and its configuration in space.

In practice, we use **Forward Kinematics** to determine the position of the end effector from the angles of each joint, and **Inverse Kinematics** to calculate the joint angles required to reach a specific end effector position.

<div align="center">
<img src="https://github.com/user-attachments/assets/5a80982d-9776-4aa6-9c2c-fdba824075ee" width="724" height="186" alt="7_3-1" />
</div>
<br>
Since the end gripper is fixed horizontally in this project, we analyze it as a <b>3DoF (3 Degrees of Freedom)</b> model and then interpret it by adding the additional length.
<p>

<div align="center">
<img src="https://github.com/user-attachments/assets/17d3bd79-796f-4db8-8b7d-57dabf09db2e" width="500" height="500" alt="7_3-2" />
</div>
<br>

**RaccoonBot Parameters**

- **Link Length:**
- $L_1 = 0$
- $L_2 = 10$
- $L_3 = 10$
- $L_4 = 6$
- **Joint Angles:** $\theta_1, \theta_2, \theta_3$

The robot's end effector is always set to be **horizontal to the ground**.

<br><br>

---

---

<br><br>

# Forward Kinematics

Calculates the coordinates of the End Effector based on the angles of each joint.

<div align="center">
<img src="https://github.com/user-attachments/assets/17d3bd79-796f-4db8-8b7d-57dabf09db2e" width="500" height="500" alt="7_3-2" />
</div>

- **Z Coordinate**

$$Z = L_1 + L_2 \sin(\theta_2) + L_3 \sin(\theta_2 + \theta_3)$$

- **P (Horizontal Distance)**

$$P = L_2 \cos(\theta_2) + L_3 \cos(\theta_2+\theta_3) + L_4$$

- **X, Y Coordinates**

$$X = P \cos(\theta_1), \quad Y = P \sin(\theta_1)$$

- **Final Summary**

$$X = (L_2 \cos(\theta_2) + L_3 \cos(\theta_2+\theta_3) + L_4)\cos(\theta_1)$$
$$Y = (L_2 \cos(\theta_2) + L_3 \cos(\theta_2+\theta_3) + L_4)\sin(\theta_1)$$
$$Z = L_1 + L_2 \sin(\theta_2) + L_3 \sin(\theta_2+\theta_3)$$

<br><br>

---

---

<br><br>

# Inverse Kinematics

Calculates the required joint angles based on the position (X, Y, Z) of the End Effector.

### 1. Calculate $\theta_1$

<div align="center">
<img src="https://github.com/user-attachments/assets/17d3bd79-796f-4db8-8b7d-57dabf09db2e" width="500" height="500" alt="7_3-2" />
</div>

$$\theta_1 = \text{atan2}(Y, X)$$

### 2. Projection to 2D Plane Coordinates

<div align="center">
<img src="https://github.com/user-attachments/assets/9444fb13-d6f4-4907-894a-c51e8d229e8b" width="500" height="450" alt="7_3-3" />
</div>

$$H = Z, \quad W = \sqrt{X^2 + Y^2}$$
$$H' = H - L_4, \quad W' = W$$

### 3. Calculate Distance D and $\theta_3$ (Law of Cosines)

<div align="center">
<img src="https://github.com/user-attachments/assets/5522f899-9c55-426e-b2bc-21c3b8858b9d" width="300" height="250" alt="7_3-4" />
</div>

$$D = \sqrt{W'^2 + (H' - L_1)^2}$$
$$\cos(\theta_3) = \frac{L_2^2 + L_3^2 - D^2}{2 L_2 L_3}$$
$$\sin(\theta_3) = \pm \sqrt{1 - (\cos(\theta_3))^2}$$
$$\theta_3 = \text{atan2}(\sin(\theta_3), \cos(\theta_3))$$

### 4. Calculate $\theta_2$

<div align="center">
<img src="https://github.com/user-attachments/assets/21f32287-28f6-4697-b248-16e32f756627" width="300" height="250" alt="7_3-5" />
</div>

$$\beta = \text{atan2}(H'-L_1, W')$$
$$\cos(\alpha) = \frac{D^2 + L_2^2 - L_3^2}{2 L_2 D}$$
$$\sin(\alpha) = \pm \sqrt{1 - (\cos(\alpha))^2}$$
$$\alpha = \text{atan2}(\sin(\alpha), \cos(\alpha))$$
$$\theta_2 = \beta - \alpha$$
