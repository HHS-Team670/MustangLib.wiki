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

## Pose estimator
- combination of vision and odometry (physical encoder values) to estimate the robot's pose (coordinate and angle)
- how vision odometry pose combination works (SwerveDrivePoseEsimator::addVisionMeasurement):
	Step 0: If the vision measurement is old enough to be outside the pose buffer's timespan, skip.

	Step 1: Get the pose odometry measured at the moment the vision measurement was made.

	Step 2: Measure the twist (the difference between 2 poses) between the odometry pose and the vision pose.

	Step 3: We should not trust the twist entirely, so instead we scale this twist by a Kalman
	gain matrix representing how much we trust vision measurements compared to our current pose.
		Kalman filter (sensor fusion algorithm) - optimal estimation algorithm

		How Kalman Filter works (Good video to watch: https://www.youtube.com/watch?v=ul3u2yLPwU0)
			- Noisy measurements have a probability distribution in which the true state lies in
			- to get an optimal estimate, multiply each probability distribution, which will result in a distribution with less variance
				- optimal state is the average of the multiplied probabiliy distributions
			- note: kalman filter math is calculated in addVisionMeasurement, if you want to see how it works, watch part 4 of the linked video

	Step 4: Convert back to Twist2d.

	Step 5: Reset Odometry to state at sample with vision adjustment.

	Step 6: Record the current pose to allow multiple measurements from the same timestamp

	Step 7: Replay odometry inputs between sample time and latest recorded sample to update the
	pose buffer and correct odometry.

	Computer vision pose estimation error (apriltags)
		- pose estimation solely through vision will have error
			- if we plot a large sample of estimated poses at fixed distances to apriltags, we get gaussian probability distributions
			- the standard deviation of these probability distributions scales exponentially with respect to distance from apriltags
				(we can graph with exponential function!)
		- with multiple apriltags, the standard deviation exponential functions vary
			- more apriltags, less error, so you can expect the function to be less steep as there are more apriltags in view


What we still need to work on (read the pose estimator section first):
	- figuring out the vision probability distribution standard deviation exponential functions for each number of possible apriltags in view
		for n apriltag(s): stddev = Ae^(Bx)
			let x be the average distance from the n apriltag(s)
		
		in MustangLib, this is quantified in VisionSubsystemBase as UnitDeviationParameters(distanceMultiplier, eulerMultiplier, minimum)
			A - eulerMultiplier
			B - distanceMultiplier

			minimum - deviation cutoff (if it's too small, default to min)
	
	to figure out each of the deviation functions:
		1. plot multiple points with n seen apriltag(s) at the same average distance to the tag, and try to include mutiple angles
			- plot separate graphs for x, y, and theta
		2. use a graphing calculator to find the standard deviation of these points for x, y, and theta (probability curve stdev)
		3. repeat steps 1 and 2 at multiple average distances to the n seen apriltag(s)
		4. estimate the stdev functions (x, y, and theta) through exponential regression
		5. record the functions and the respective number of apriltags it corresponds with
		6. repeat this process n times (with 1 apriltag, 2 apriltags, 3 apriltags, ... n apriltags seen)

	in VisionSubsystemBase, these deviation functions are stored as a Map, with the key being the number of tags seen, and the value being TagCountDeviation
		TagCountDeviation is an object that contains the three UnitDeviationParams: x, y, and theta