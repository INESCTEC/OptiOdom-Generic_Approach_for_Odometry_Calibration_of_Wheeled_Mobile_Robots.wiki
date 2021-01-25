# Kallasi et al.

([[back|Literature]])

- [Parameters of the Robot](#parameters-of-the-robot-up)
- [Procedure](#procedure-up)
- [Calibration](#calibration-up)
  - [Angular displacement](#angular-displacement-up)
  - [Least-squares algorithm](#least-squares-algorithm-up)
  - [Kinematic parameters](#kinematic-parameters-up)

## Parameters of the Robot ([up](#kallasi-et-al))

- D: diameter of the driven/front wheel
- l: distance between the front and the rear wheels
- αoff: steering angle offset
- n: reduction ratio (\[n:1\]) of the transmission coupled with each motor of the wheels
- Ce: resolution (ppr) of the encoder coupled with each motor of the wheels

## Procedure ([up](#kallasi-et-al))

1. Measure the absolute orientation of the robot and initialize the odometry system with that position
2. Run the robot through a curvilinear motion in CW direction (ω < 0):
   - Set the initial radius (R0) taking into consideration the available space (ω0 = v / R0 or ω0 = vn / R0)
   - Set a radius decreasing ration (r%)
   - Update the linear velocities of the robot after each 180º curve (v{l+1} = r% * v{l} or vn{l+1} = r% * vn{l})
   - Measure the absolute **orientation** after the robot has gone through a 180º curve (based on odometry)
3. Repeat steps 1-2 if needed (for noise robustness)
4. Repeat steps 1-3 in CCW direction
5. Compute the kinematic parameters using the least-squares algorithm
6. Adjust the robot parameters given the result from the previous step

## Calibration ([up](#kallasi-et-al))

### Angular displacement ([up](#kallasi-et-al))

![lit-kallasi-w-displac](https://user-images.githubusercontent.com/36474064/105779034-7689a580-5f65-11eb-900a-19d610101f5c.png)

### Least-squares algorithm ([up](#kallasi-et-al))

![lit-kallasi-ab-mat](https://user-images.githubusercontent.com/36474064/105779515-750cad00-5f66-11eb-8b1e-8c8bd2d25797.png)

![lit-kallasi-phi-mat](https://user-images.githubusercontent.com/36474064/105779628-aa18ff80-5f66-11eb-9d1d-fa447a5b4090.png)

### Kinematic parameters ([up](#kallasi-et-al))

![lit-kallasi-param](https://user-images.githubusercontent.com/36474064/105779826-13990e00-5f67-11eb-9410-e02872ab5454.png)

([[back|Literature]])