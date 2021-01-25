# UMBmark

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

## Parameters of the Robot ([up](#umbmark))

- Di: diameter of the wheels
- b: distance between the right and left wheels
- n: reduction ratio ([n:1]) of the transmission coupled with each motor of the wheels
- Ce: resolution (ppr) of the encoder coupled with each motor of the wheels

## Systematic Errors ([up](#umbmark))

### Unequal wheel diameters ([up](#umbmark))

![lit-umbmark-ed](https://user-images.githubusercontent.com/36474064/105705251-dbaeae00-5f07-11eb-977f-215052926dcf.png)

### Wheelbase uncertainty ([up](#umbmark))

![lit-umbmark-eb](https://user-images.githubusercontent.com/36474064/105705254-dc474480-5f07-11eb-8a0f-1ef0b14221aa.png)

### Scaling error ([up](#umbmark))

**Note:** the UMBmark method assumes that the scaling error was already corrected.

![lit-umbmark-es](https://user-images.githubusercontent.com/36474064/105705258-dd787180-5f07-11eb-81df-6d0b76aeb319.png)

## Initialization ([up](#umbmark))

![lit-umbmark-b0](https://user-images.githubusercontent.com/36474064/105705707-760ef180-5f08-11eb-96a2-c6dbe2e69032.png)

![lit-umbmark-d0](https://user-images.githubusercontent.com/36474064/105705708-76a78800-5f08-11eb-9868-e9cbac4d0f40.png)

## Procedure ([up](#umbmark))

1. Measure the absolute position of the robot and initialise the odometry system with that position
2. Run the robot through a 4x4 m square in CW (clockwise) direction:
   - Stop after each 4 m straight segment
   - Make a total of four 90º "on-the-spot" rotations (includes the final rotation at the starting zone)
   - Run the vehicle slowly and adjust wheels acceleration to avoid slippage
3. Upon return to the starting zone, measure the absolute position of the robot
4. Compare the absolute position (e.g., using a tracking system) to the computed position by odometry data
5. Repeat steps 1-4 for four more times (number of total runs: 5)
6. Repeat steps 1-5 in CCW (counter-clockwise) direction
7. Adjust the robot parameters

## Calibration ([up](#umbmark))

### Return position errors ([up](#umbmark))

![lit-umbmark-epsilon](https://user-images.githubusercontent.com/36474064/105706392-63e18300-5f09-11eb-9a39-e5d3518eb8f8.png)

### Centers of gravity ([up](#umbmark))

![lit-umbmark-cg](https://user-images.githubusercontent.com/36474064/105706393-647a1980-5f09-11eb-95b1-917684fce4f0.png)

### Systematic errors estimations ([up](#umbmark))

- L: square side length
- β: orientation error associated with unequal wheels diameters
- R: radius of curvature (relative to an expected straight path)
- α: orientation error associated with wheelbase uncertainty

![lit-umbmark-syserr](https://user-images.githubusercontent.com/36474064/105706804-ef5b1400-5f09-11eb-895f-f4e79598abe7.png)

**Note:** the article does not defines if the wheelbase used for computing Ed is the nominal (initial estimation) or the calibrated wheelbase. Therefore, the method's implementation developed for the project considers the calibrated wheelbase.

### Correction of the robot parameters ([up](#umbmark))

![lit-umbmark-adjust](https://user-images.githubusercontent.com/36474064/105706808-f08c4100-5f09-11eb-835a-553d86b87242.png)

([[back|Literature]])