# Kinematics

([[back|Home]])

This page defines the kinematics for the steering geometries implemented in the repository and in the article. These geometries are the following ones:

- [Differential Drive](#differential-drive-up) ( [forward](#forward-kinematics-up) / [inverse](#inverse-kinematics-up) )
- [Ackerman/Tricycle](#ackermantricycle-up) ( [forward](#forward-kinematics-up-1) / [inverse](#inverse-kinematics-up-1) )
- [Omnidirectional](#omnidirectional-up) ( [forward](#forward-kinematics-up-2) / [inverse](#inverse-kinematics-up-2) )

**Note:** the positive direction of the motors and data from the encoders is defined by the direction of vi (linear velocity of the wheel i)! This consideration is crucial for the method to work properly.

## Differential Drive ([up](#kinematics))

![kin-diff(compressed)](https://user-images.githubusercontent.com/36474064/105371679-bf0b3100-5bfc-11eb-8e5d-4157edc4eb4b.png)

- {Xr,Yr}: local coordinate frame of the robot
- {Xw,Yw}: world's coordinate frame
- Di: diameter of the wheels
- b: distance between the right and left wheels
- n: reduction ratio (\[n:1\]) of the transmission coupled with each motor of the wheels
- Ce: resolution (ppr) of the encoder coupled with each motor of the wheels
- #ii: number of thicks counted from the encoder of the wheel i
- Δdi: linear displacement of the wheel i
- Δd: linear displacement of the robot
- Δθ: angular displacement of the robot
- {xk,yk,θk}: odometry estimations for the robot's pose (position and orientation) at the time instant k
- v: linear velocity of the robot
- ω: angular velocity of the robot
- vi: linear velocity of the wheel i
- dot{φi}: angular velocity of the wheel i

### Forward kinematics ([up](#kinematics))

**Linear displacement of the wheels**

![kin-diff-wh-w-displac](https://user-images.githubusercontent.com/36474064/105365953-b6176100-5bf6-11eb-8272-53a9e7d740ac.png)

**Linear and angular displacements of the robot**

![kin-diff-rob-v-displac](https://user-images.githubusercontent.com/36474064/105366183-ef4fd100-5bf6-11eb-8660-c47177439a73.png)

![kin-diff-rob-w-displac](https://user-images.githubusercontent.com/36474064/105366177-eeb73a80-5bf6-11eb-90e4-a497035b7822.png)

**Odometry estimation for the robot's pose**

![kin-diff-rob-odo](https://user-images.githubusercontent.com/36474064/105366541-5f5e5700-5bf7-11eb-8025-2e891a8b9f29.png)

### Inverse kinematics ([up](#kinematics))

**Linear velocity of the wheels**

![kin-diff-rob-vw](https://user-images.githubusercontent.com/36474064/105366542-5f5e5700-5bf7-11eb-8e2e-cf0b99f523af.png)

**Angular velocity of the wheels**

![kin-diff-wh-w](https://user-images.githubusercontent.com/36474064/105366539-5ec5c080-5bf7-11eb-9370-b85c4903e443.png)

## Ackerman/Tricycle ([up](#kinematics))

![kin-tricyc(compressed)](https://user-images.githubusercontent.com/36474064/105372071-275a1280-5bfd-11eb-9cc9-11d50bc19d9d.png)

- {Xr,Yr}: local coordinate frame of the robot
- {Xw,Yw}: world's coordinate frame
- D: diameter of the driven/front wheel
- l: distance between the front and the rear wheels
- αoff: steering angle offset
- n: reduction ratio (\[n:1\]) of the transmission coupled with each motor of the wheels
- Ce: resolution (ppr) of the encoder coupled with each motor of the wheels
- #ii: number of thicks counted from the encoder of the wheel i
- Δdf: linear displacement of the driven/front wheel
- Δd: linear displacement of the robot
- Δθ: angular displacement of the robot
- {xk,yk,θk}: odometry estimations for the robot's pose (position and orientation) at the time instant k
- v: linear velocity of the robot
- ω: angular velocity of the robot
- α: steering angle (without considering αoff)
- vf: linear velocity of the driven/front wheel
- dot{φf}: angular velocity of the driven/front wheel

### Forward kinematics ([up](#kinematics))

**Linear displacement of the wheels**

![kin-diff-wh-w-displac](https://user-images.githubusercontent.com/36474064/105365953-b6176100-5bf6-11eb-8272-53a9e7d740ac.png)

**Linear and angular displacements of the robot**

![kin-ackertricyc-rob-v-displac](https://user-images.githubusercontent.com/36474064/105367189-1a86f000-5bf8-11eb-847d-30cc0a40eec9.png)

![kin-ackertricyc-rob-w-displac](https://user-images.githubusercontent.com/36474064/105367191-1a86f000-5bf8-11eb-8883-5f403c8a7411.png)

**Odometry estimation for the robot's pose**

![kin-diff-rob-odo](https://user-images.githubusercontent.com/36474064/105366541-5f5e5700-5bf7-11eb-8025-2e891a8b9f29.png)

### Inverse kinematics ([up](#kinematics))

**Steering angle**

![kin-ackertricyc-wh-alpha](https://user-images.githubusercontent.com/36474064/105367187-19ee5980-5bf8-11eb-83c5-8cd245401230.png)

**Linear velocity of the driven/front wheel**

![kin-ackertricyc-rob-wh-v](https://user-images.githubusercontent.com/36474064/105651962-24d31380-5eb0-11eb-81b5-d842f3979e96.png)

**Angular velocity of the wheels**

![kin-diff-wh-w](https://user-images.githubusercontent.com/36474064/105366539-5ec5c080-5bf7-11eb-9370-b85c4903e443.png)

## Omnidirectional ([up](#kinematics))

**Three-wheeled omnidirectional robot**

![kin-omni(3)(compressed)](https://user-images.githubusercontent.com/36474064/105376499-ba954700-5c01-11eb-9cd6-546b0080a778.png)

**Four-wheeled omnidirectional robot**

![kin-omni(4)(compressed)](https://user-images.githubusercontent.com/36474064/105376502-bb2ddd80-5c01-11eb-8c37-964da4dc9ee6.png)

- {Xr,Yr}: local coordinate frame of the robot
- {Xw,Yw}: world's coordinate frame
- Di: diameter of the wheels
- l: distance from the robot's geometric center to the wheels' contact point with the ground
- l1: distance between the robot's front and rear wheels
- l2: distance between the robot's left and right wheels
- n: reduction ratio (\[n:1\]) of the transmission coupled with each motor of the wheels
- Ce: resolution (ppr) of the encoder coupled with each motor of the wheels
- #ii: number of thicks counted from the encoder of the wheel i
- Δdi: linear displacement of the wheel i
- Δd: linear displacement of the robot
- Δθ: angular displacement of the robot
- {xk,yk,θk}: odometry estimations for the robot's pose (position and orientation) at the time instant k
- v: linear velocity of the robot
- vn: linear normal velocity of the robot
- ω: angular velocity of the robot
- vi: linear velocity of the wheel i
- dot{φi}: angular velocity of the wheel i

**Parameters of an omnidirectional wheel**

![kin-omni-wh(compressed)](https://user-images.githubusercontent.com/36474064/105372513-92a3e480-5bfd-11eb-8192-8c5a5761effb.png)

- (li,αi): polar coordinates of the  wheel i relative to the robot coordinate frame
- βi: angle of the wheel i plane relative to the robot chassis
- γi: angle between the roller axis and the wheel i plane



_Three-wheeled omnidirectional robot:_

| i | l (m) | α (rad) | β (rad) | γ (rad) |
|---|-------|---------|---------|---------|
| 1 | l     | -pi/3   | 0       | 0       |
| 2 | l     | pi/3    | 0       | 0       |
| 3 | l     | pi      | 0       | 0       |

- Four-wheeled omnidirectional robot:

| i | l (m)                       | α (rad)        | β (rad)   | γ (rad) |
|---|-----------------------------|----------------|-----------|---------|
| 1 | sqrt( (l1/2)^2 + (l2/2)^2 ) | α = atan(l2/l1)| pi/2 - α  | -pi/4   |
| 2 | sqrt( (l1/2)^2 + (l2/2)^2 ) | -α             | -pi/2 + α | pi/4    |
| 3 | sqrt( (l1/2)^2 + (l2/2)^2 ) | pi - α         | -pi/2 + α | pi/4    |
| 4 | sqrt( (l1/2)^2 + (l2/2)^2 ) | pi + α         | pi/2 - α  | -pi/4   |

### Forward kinematics ([up](#kinematics))

![kin-omni-j-inv](https://user-images.githubusercontent.com/36474064/105368700-b533fe80-5bf9-11eb-8169-3a9f2f67057b.png)

![kin-omni-j-inv(3)](https://user-images.githubusercontent.com/36474064/105368697-b49b6800-5bf9-11eb-9116-c06c36044793.png)

![kin-omni-j-inv(4)](https://user-images.githubusercontent.com/36474064/105368698-b533fe80-5bf9-11eb-9296-4943290e9dd8.png)

**Linear displacement of the wheels**

![kin-diff-wh-w-displac](https://user-images.githubusercontent.com/36474064/105365953-b6176100-5bf6-11eb-8272-53a9e7d740ac.png)

**Linear and angular displacements of the robot**

![kin-omni-rob-vvnw-displac](https://user-images.githubusercontent.com/36474064/105368704-b6652b80-5bf9-11eb-856b-a611b00a6d85.png)

![kin-omni-j(3)](https://user-images.githubusercontent.com/36474064/105368691-b402d180-5bf9-11eb-8971-02967b81b68a.png)

![kin-omni-j(4)](https://user-images.githubusercontent.com/36474064/105368694-b49b6800-5bf9-11eb-9c7f-cd3f679f12ee.png)

**Odometry estimation for the robot's pose**

![kin-omni-rob-odo](https://user-images.githubusercontent.com/36474064/105368701-b5cc9500-5bf9-11eb-9438-bad9c8f4296d.png)

### Inverse kinematics ([up](#kinematics))

**Linear velocity of the wheels**

![kin-omni-rob-v](https://user-images.githubusercontent.com/36474064/105368703-b5cc9500-5bf9-11eb-96ca-f293cd3710e7.png)

**Angular velocity of the wheels**

![kin-diff-wh-w](https://user-images.githubusercontent.com/36474064/105366539-5ec5c080-5bf7-11eb-9370-b85c4903e443.png)

([[back|Home]])