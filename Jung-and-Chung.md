# Jung and Chung

([[back|Literature]])

- [Parameters of the Robot](#parameters-of-the-robot-up)
- [Systematic Errors](#systematic-errors-up)
  - [Unequal wheel diameters](#unequal-wheel-diameters-up)
  - [Wheelbase uncertainty](#wheelbase-uncertainty-up)
  - [Scaling error](#scaling-error-up)
- [Initialization](#initialization-up)
- [Procedure](#procedure-up)
- [Calibration](#calibration-up)
  - [Return position errors](#return-position-errors-up)
  - [Centers of gravity](#centers-of-gravity-up)
  - [Systematic errors estimations](#systematic-errors-estimations-up)
  - [Correction of the robot parameters](#correction-of-the-robot-parameters-up)

## Parameters of the Robot ([up](#jung-and-chung))

- Di: diameter of the wheels
- b: distance between the right and left wheels
- n: reduction ratio ([n:1]) of the transmission coupled with each motor of the wheels
- Ce: resolution (ppr) of the encoder coupled with each motor of the wheels

## Systematic Errors ([up](#jung-and-chung))

### Unequal wheel diameters ([up](#jung-and-chung))

![lit-umbmark-ed](https://user-images.githubusercontent.com/36474064/105705251-dbaeae00-5f07-11eb-977f-215052926dcf.png)

### Wheelbase uncertainty ([up](#jung-and-chung))

![lit-umbmark-eb](https://user-images.githubusercontent.com/36474064/105705254-dc474480-5f07-11eb-8a0f-1ef0b14221aa.png)

### Scaling error ([up](#jung-and-chung))

**Note:** Jung and Chung assume that the scaling error was already corrected.

![lit-umbmark-es](https://user-images.githubusercontent.com/36474064/105705258-dd787180-5f07-11eb-81df-6d0b76aeb319.png)

## Initialization ([up](#jung-and-chung))

![lit-umbmark-b0](https://user-images.githubusercontent.com/36474064/105705707-760ef180-5f08-11eb-96a2-c6dbe2e69032.png)

![lit-umbmark-d0](https://user-images.githubusercontent.com/36474064/105705708-76a78800-5f08-11eb-9868-e9cbac4d0f40.png)

## Procedure ([up](#jung-and-chung))

1. Measure the absolute position and orientation of the robot, and initialise the odometry system with that pose
2. Run the robot through a 2x2 m square in CW (clockwise) direction:
   - Stop after each 2 m straight segment
   - Make a total of four 90º "on-the-spot" rotations (includes the final rotation at the starting zone)
   - Run the vehicle slowly and adjust wheels acceleration to avoid slippage
3. Upon return to the starting zone, measure the absolute position and orientation of the robot
4. Compare the absolute pose (e.g., using a tracking system) to the computed pose by odometry data
5. Repeat steps 1-4 for four more times (number of total runs: 5)
6. Repeat steps 1-5 in CCW (counter-clockwise) direction
7. Adjust the robot parameters

## Calibration ([up](#jung-and-chung))

### Return position errors ([up](#jung-and-chung))

![lit-umbmark-epsilon](https://user-images.githubusercontent.com/36474064/105706392-63e18300-5f09-11eb-9a39-e5d3518eb8f8.png)

### Centers of gravity ([up](#jung-and-chung))

![lit-umbmark-cg](https://user-images.githubusercontent.com/36474064/105706393-647a1980-5f09-11eb-95b1-917684fce4f0.png)

### Systematic errors estimations ([up](#jung-and-chung))

- L: square side length
- αeb, αed: orientation error occurred after "on-the-spot" rotations due to wheelbase uncertainty and unequal wheels diameters
- βed: orientation error after straigh segments due to unequal wheels diameters
- R: radius of curvature (relative to an expected straight path)

![lit-jungchung-syserr](https://user-images.githubusercontent.com/36474064/105708611-9c369080-5f0c-11eb-96be-2113c89a7dbb.png)

### Correction of the robot parameters ([up](#jung-and-chung))

![lit-umbmark-adjust](https://user-images.githubusercontent.com/36474064/105706808-f08c4100-5f09-11eb-835a-553d86b87242.png)

([[back|Literature]])