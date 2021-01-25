# Experimental Setup

([[back|Home]])

- [Robots Used in the Experiments](#robots-used-in-the-experiments-up) ( [diff](#differential-drive-up) / [tricyc](#tricycle-up) / [omni3](#three-wheeled-omnidirectional-robot-up) / [omni4](#four-wheeled-omnidirectional-robot-up) )
- [Measurement Tracking System](#measurement-tracking-system-up)

## Robots Used in the Experiments ([up](#experimental-setup))

### Differential Drive ([up](#experimental-setup))

![exp-robot-diff](https://user-images.githubusercontent.com/36474064/105524488-9b68e900-5cd7-11eb-8768-35057edc9e14.png)

- n = 43.7
- Ce = 64 ppr
- b = 0.2 m
- Dr = Dl = 0.084 m
- Placement of the OptiTrack reflective markers:
  - 4 on top of the robot
  - 2 on the center of each driven wheel (only needed at the beginning of a data acquisition)

### Tricycle ([up](#experimental-setup))

![exp-robot-tricyc](https://user-images.githubusercontent.com/36474064/105524496-9d32ac80-5cd7-11eb-9201-5500fdaa65e6.png)

- n = 1
- Ce = 1600 (stepper motor)
- l = 0.15 m
- D = 0.065 m
- Placement of the OptiTrack reflective markers:
  - 4 on top of the robot
  - 2 on the center of each rear wheel (only needed at the beginning of a data acquisition)

### Three-Wheeled Omnidirectional Robot ([up](#experimental-setup))

![exp-robot-omni3](https://user-images.githubusercontent.com/36474064/105524490-9c017f80-5cd7-11eb-946a-c8a2c7bd5e39.png)

- n = 12
- Ce = 1024 ppr (the firmware detects the transition between impulses on the 2 channels of the encoders)
- l = 0.195 m
- D1 = D2 = D3 = 0.102 m
- Placement of the OptiTrack reflective markers:
  - 4 on top of the robot (due to the mechanical  construction, 3 markers on the top allow the estimation of the robot's logic center)

### Four-Wheeled Omnidirectional Robot ([up](#experimental-setup))

![exp-robot-omni4](https://user-images.githubusercontent.com/36474064/105524494-9c9a1600-5cd7-11eb-90ed-f3b32c6192ad.png)

- n = 1
- Ce = 1 (the data sent by the robot's firmware is in rad/s)
- l1 = l2 = 0.2 m
- D1 = D2 = D3 = D4 = 0.06 m
- Placement of the OptiTrack reflective markers:
  - 4 on top of the robot 
  - 4 on the center of each driven wheel (only needed at the beginning of a data acquisition)

## Measurement Tracking System ([up](#experimental-setup))

**OptiTrack Motion Capture system:**

- 6 Flex3 InfraRed cameras
- Usable area: 3m x 2.5m (total area: 6m x 2.5m)

_(area available for the experiments)_

![experiments-space-0](https://user-images.githubusercontent.com/36474064/105740122-c732db80-5f30-11eb-9b0e-4ca7b5b6032c.jpg)

![experiments-space-1](https://user-images.githubusercontent.com/36474064/105739958-994d9700-5f30-11eb-9d6e-38758962e4b9.jpg)

![experiments-space-2](https://user-images.githubusercontent.com/36474064/105739967-9a7ec400-5f30-11eb-9c90-9f3d3299c2a0.jpg)

![experiments-space-3](https://user-images.githubusercontent.com/36474064/105739972-9b175a80-5f30-11eb-8b9d-2190ab449cb1.jpg)

**Note:** the carpet put on the floor is needed to reduce the light reflections that could perturbe the OptiTrack measurements, even though we can put masks on the light reflections in Motive (software platform designed to control the OptiTrack motion capture system).

_(Flex3 IR camera)_

![exp-optitrack-flex3-camera](https://user-images.githubusercontent.com/36474064/105526626-9194b500-5cda-11eb-9dc4-37f474d5f478.png)

([[back|Home]])