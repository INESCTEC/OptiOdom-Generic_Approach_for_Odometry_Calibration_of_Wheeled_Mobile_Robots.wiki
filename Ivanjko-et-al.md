# Ivanjko et al.

([[back|Literature]])

- [Parameters of the Robot](#parameters-of-the-robot-up)
- [Initialization](#initialization-up)
- [Procedure](#procedure-up)
- [Calibration](#calibration-up)
  - [Optimal value search of {kDR,kDL}](#optimal-value-search-of-kdrkdl-up)
  - [Optimal value search of {kb}](#optimal-value-search-of-kb-up)
  - [Optimization algorithm](#optimization-algorithm-up)

## Parameters of the Robot ([up](#ivanjko-et-al))

- Di: diameter of the wheels
- b: distance between the right and left wheels
- n: reduction ratio ([n:1]) of the transmission coupled with each motor of the wheels
- Ce: resolution (ppr) of the encoder coupled with each motor of the wheels

## Initialization ([up](#ivanjko-et-al))

![lit-ivanjko-init](https://user-images.githubusercontent.com/36474064/105741672-8045e580-5f32-11eb-88b1-c3022ba48720.png)

**Note:** this method does not have any restriction in terms of the parameters initialization. Note that K * kinParam is the value used in each iteration of this algorithm.

## Procedure ([up](#ivanjko-et-al))

1. Measure the absolute position of the robot and initialise the odometry system with that position
2. Run the robot through a 5m straight line:
   - Stop after completing the straight line
   - Measure the absolute pose of the robot
   - Save the odometry data (impulses count)
3. Run the robot through a 180º "on-the-spot" rotation in CW (clockwise) direction:
   - Stop after completing the rotation
   - Measure the absolute pose of the robot
   - Save the odometry data (impulses count)
4. Repeat steps 3 in CCW (counter-clockwise) direction
5. Repeat steps 1-4 for four more times (number of total runs: 5)
6. Perform the optimisation procedure
7. Adjust the robot parameters

## Calibration ([up](#ivanjko-et-al))

### Optimal value search of {kDR,kDL} ([up](#ivanjko-et-al))

![lit-ivanjko-kd](https://user-images.githubusercontent.com/36474064/105743213-5b527200-5f34-11eb-9c0c-f045dd1db43b.png)

### Optimal value search of {kb} ([up](#ivanjko-et-al))

![lit-ivanjko-kb](https://user-images.githubusercontent.com/36474064/105743219-5c839f00-5f34-11eb-90d8-17605eed2c1f.png)

### Optimization algorithm ([up](#ivanjko-et-al))

1. Initialise the adjustment parameters:
   - Kd = [1,1]
   - Kb = [1]
2. Optimise Kd (**note:** in this step, only the data retrieve from the straight line is used)
3. Optimise Kb (**note:** in this step, only the data retrieve from the "on-the-spot" rotations is used)
4. Adjust the robot parameters
   - b = Kb * b
   - Dr = Kd(1) * Dr
   - Dl = Kd(2) * Dl
5. Repeat steps 1-4 if the parameters variation was less than, e.g., 0.1%

([[back|Literature]])