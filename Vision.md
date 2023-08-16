# Vision
## What vision is:
Using what the robot sees to let it understand the environment around it. (apriltags)

## Why:
let robot accurately determine its location --> more automation (accurate auton, even on the fly auto paths during teleop)

## How:
### Hardware:
- Raspberry pi
	a mini computer
- global shutter camera(s)
	unlike rolling shutter, global shutter cameras take a picture at once. This means no distortion when moving

### Software:
- Photonvision
	vision software for frc. Does most of the complicated vision math for us (like solvepnp which maps 2d -> 3d)
- odometry + vision pose estimator

## Setup
1. set up hardware
	a. flash photonvision software onto pi (the micro sd card)
		- balena etcher or raspberry pi imager + sd card reader
	b. plug in camera(s) into pi
	c. give pi power
	d. connect pi to roborio via ethernet cable
		- ensure photonvision is connected by connecting to robot network and accessing photonvision using "photonvision.local:5800"
		- set pi to static ip, 10.6.70.x
	e. calibrate cameras using checkerboard
		- this is to let photonvision estimate the shape of the lens, so vision calculations are more accurate

2. set up software (visionsubsystembase config)
	a. coordinates of each apriltag on the field
	b. camera names
	c. 3d offsets of cameras from the robot's center in robot coordinate system (https://docs.wpilib.org/en/stable/docs/software/advanced-controls/geometry/coordinate-systems.html)
	d. filters:
		i. amount of ambiguity to filter out
		ii. max number of apriltags in a frame to filter 
		iii. possible apriltag combos
	(figure these out with logic)
	e. vision trust values based on number of apriltags seen