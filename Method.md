# A Novel Approach for Odometry Calibration on Wheeled Robots: Theory Formulation

([[back|Home]])

- [Test Path](#test-path-up)
- [Calibration Procedure](#calibration-procedure-up)

The odometry equations can be defined to a time instant in which it is possible to obtain a known pose from a tracking system:

_(Differencial drive and Ackerman/tricycle)_

![method-odomv2-diffackertricyc](https://user-images.githubusercontent.com/36474064/105515135-3c51a700-5ccc-11eb-835a-d69388ba6e7b.png)

_(Omnidirectional)_

![method-odomv2-omni](https://user-images.githubusercontent.com/36474064/105515134-3bb91080-5ccc-11eb-8e6e-eb8f7d8f4147.png)

**Note:** the time instants i and k are time instants where we have available ground-truth data for the robot's pose (_x_, _y_, _θ_).

Therefore, we propose that we estimate the kinematic parameters by minimising a cost function that represents the sum of squares of the position errors. Any iterative optimisation algorithm could be used. The one implemented for our method was the improved Resilient Propagation without weight-backtracking (iRprop-) formulated  by Igel and Husken.The advantages of using a Rprop algorithm is that it is only a first-order optimisation algorithm, highly accurate and robust, simple  to  implement, and provides good results in terms of convergence speed.

![method-opti1](https://user-images.githubusercontent.com/36474064/105516857-41aff100-5cce-11eb-859e-12e1f445a58c.png)

![method-opti2](https://user-images.githubusercontent.com/36474064/105516858-41aff100-5cce-11eb-805b-9f4a7c934be3.png)

## Test Path ([up](#a-novel-approach-for-odometry-calibration-on-wheeled-robots-theory-formulation))

![method_test-path(compressed)](https://user-images.githubusercontent.com/36474064/105518144-d404c480-5ccf-11eb-94be-787d0f77d744.png)

- N: total of runs
- R0: initial radius
- r%: radius decrease ratio (after 180º angular displacements over the path)
- #180º: number of 180º angular displacements that compose the path (the figure illustrates an example with #180º = 0)

As for the processing the ground-truth data, the following two examples illustrate 2 possible approaches. The first approach defines a path segment as the sub-path between the initial position and the data acquisition points along the path, while the second approach defines a sub-path between the data acquisition points and the final pose. However, segments of these two approaches can be correlated with each other if the robot performs the same motion over a segment. In other to have only uncorrelated data for the optimization procedure, we implemented the first approach. However, the other one could also be used.

![method_path-segments_1(compressed)](https://user-images.githubusercontent.com/36474064/105518142-d36c2e00-5ccf-11eb-9315-52a5952b2746.png)
![method_path-segments_2(compressed)](https://user-images.githubusercontent.com/36474064/105518143-d404c480-5ccf-11eb-8f2b-4edf92a88628.png)

## Calibration Procedure ([up](#a-novel-approach-for-odometry-calibration-on-wheeled-robots-theory-formulation))

1. Measure  the  absolute  position  of  the  robot  and  initialize  the  odometry  system  with  that position (the orientation can be initialized with 0º)
2. Run the robot through a curvilinear motion in CW direction (ω < 0):
   - Set the initial radius (R0) taking into consideration the available space (ω0 = v / R0 or ω0 = vn / R0)
   - Set a radius decreasing ration (r%)
   - Update the linear velocities of the robot after each l 180º curve (v{l+1} = r% * v{l} or vn{l+1} = r% * vn{l})
   - Measure the absolute position after the robot has gone through 0.5m linear displacement (based on odometry)
3. Repeat steps 1-2 for two more times (N/2{diff,tricyc} and N/4{\omni} = 3)
4. Repeat steps 1-3 in CCW direction
5. Omnidirectional robot: repeat steps 1-4 with linear velocity in direction of vn
6. Perform the optimization procedure
7. Adjust the robot parameters given the result from the previous step

([[back|Home]])