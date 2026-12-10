---
tags:
  - lecture-slide
  - uni
course: Master
lecture: null
date: 2026-12-07
---

### Inertia
To calc the inertia of the gimbal with the heavy lens we use [[Formelsamling Fysik#Masseinertimoment for simple legemer|Inerti]].


#### Pitch
$$
I=\frac{1}{4}MR^2+\frac{1}{12}ML^2
$$
Where $M=118.5[\text{g}]$ and $L=50[\text{mm}]$ and $R=39[\text{mm}]$.
$$
I=\frac{1}{4}118.5[\text{g}]\cdot 39^2[\text{mm}]+\frac{1}{12}118.5[\text{g}]\cdot 50^2[\text{mm}]
$$

$$
I=6.97e^{-05}[\text{kg}\cdot\text{m}^2]
$$
#### yaw


### Torque
To calculate the torque needed to drive the gimbal we use:
$$
\tau=I\cdot\alpha
$$
Where our desired max $\alpha$ is $10\left[ \frac{\text{rad}}{\text{s}^2} \right]$

#### Pitch
$$
\tau=6.97e^{-5}\cdot10\left[ \frac{\text{rad}}{\text{s}^2} \right]=6.9e^{-4}[\text{Nm}]
$$

