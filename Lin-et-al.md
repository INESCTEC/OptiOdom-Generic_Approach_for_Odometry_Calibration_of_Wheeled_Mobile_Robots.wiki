# Lin et al.

([[back|Literature]])

- [Parameters of the Robot](#parameters-of-the-robot-up)
- [Procedure](#procedure-up)
- [Calibration](#calibration-up)
  - [Matriz Jomni](#matriz-jomni-up)
  - [Simplified odometry equations](#simplified-odometry-equations-up)
  - [Least-squares algorithm](#least-squares-algorithm-up)

## Parameters of the Robot ([up](#lin-et-al))

- Di: diameter of the wheels
- n: reduction ratio (\[n:1\]) of the transmission coupled with each motor of the wheels
- Ce: resolution (ppr) of the encoder coupled with each motor of the wheels

**Three-wheeled omnidirectional robot:**

- l: distance from the robot's geometric center to the wheels' contact point with the ground

**Four-wheeled omnidirectional robot:**

- l1: distance between the robot's front and rear wheels
- l2: distance between the robot's left and right wheels

## Procedure ([up](#lin-et-al))

1. Measure the absolute position and orientation (**note:** the method requires both position and orientation data) of the robot and initialize the odometry system with that position
2. Run the robot through a curvilinear motion in CW direction (ω < 0):
   - Set the initial radius (R0) taking into consideration the available space (ω0 = v / R0 or ω0 = vn / R0)
   - Set a radius decreasing ration (r%)
   - Update the linear velocities of the robot after each l 180º curve (v{l+1} = r% * v{l} or vn{l+1} = r% * vn{l})
   - Measure the absolute **pose** after the robot has gone through 0.5m linear displacement (based on odometry)
3. Repeat steps 1-2 if needed (for noise robustness)
4. Repeat steps 1-3 in CCW direction
5. Repeat steps 1-4 with linear velocity in direction of vn
6. Compute the kinematic parameters using the least-squares algorithm
7. Adjust the robot parameters given the result from the previous step

## Calibration ([up](#lin-et-al))

### Matriz Jomni ([up](#lin-et-al))

![lit-lin-j](https://user-images.githubusercontent.com/36474064/105780330-1ba57d80-5f68-11eb-8b6c-363156b4829c.png)

**Note:** even though it could be set all the matrices' coefficients unknown, the shapes of Jomni3 and Jomni4 are already known due to the definition of forward kinematics for the three and four-wheeled omnidirectional robots.

### Simplified odometry equations ([up](#lin-et-al))

_(example for the three-wheeled omnidirectional robot; the four-wheeled is very similar!)_

![lit-lin-r](https://user-images.githubusercontent.com/36474064/105780794-27de0a80-5f69-11eb-909e-bd78ed673d70.png)

![lit-lin-m](https://user-images.githubusercontent.com/36474064/105780791-27457400-5f69-11eb-8020-ebbbf584d873.png)

![lit-lin-odo](https://user-images.githubusercontent.com/36474064/105780774-1e54a280-5f69-11eb-9979-65dfe761db47.png)

### Least-squares algorithm ([up](#lin-et-al))

(three-wheeled omnidirectional robot)

![lit-lin-komni3](https://user-images.githubusercontent.com/36474064/105781476-953e6b00-5f6a-11eb-8df2-6838222028f9.png)

![lit-lin-leastsqomni3](https://user-images.githubusercontent.com/36474064/105781479-966f9800-5f6a-11eb-9790-db4950d7d081.png)

(four-wheeled omnidirectional robot)

![lit-lin-komni4](https://user-images.githubusercontent.com/36474064/105781904-4e04aa00-5f6b-11eb-860d-246dc87bb589.png)

![lit-lin-leastsqomni4](https://user-images.githubusercontent.com/36474064/105781906-4e9d4080-5f6b-11eb-8e6e-ff3c12eae73b.png)

([[back|Literature]])