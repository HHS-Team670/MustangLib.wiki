# Autonomous
#### Authors: Justin Hwang
#### Date: 7/13/2023

# Autonomous planning and setup
1.  First, ensure that your [[Field Markings]] are as accurate as possible
2.  Plan your autonomous routines efficiently. **Realistically, you can only refine two or three**.
3.  Add the routines to PathPlanner, including waypoints.
4.  Create a class that extends `SequentialCommandGroup` and implements `MustangCommand` (See `CenterEngage.java` in `2023-Robot` for reference)

# Autonomous testing
Testing autonomous routines can be incredibly [tedious, time consuming, and frustrating](https://www.youtube.com/watch?v=RTX3hRpmB8g). While testing, use the following information to reduce variance from one trial to the next. This will help to converge on an effective, consistent autonomous routine as quickly as possible.

- Don't make the robot turn too quickly. The slow turn on the left is preferred over the fast turn on the right. When the robot turns too quickly, it varies more from one trial to the next.

![Slow turn](auton_images/slow180.gif) ![Fast turn](auton_images/fast180.gif)

- Adjust the curve using the handles, NOT by adding another waypoint. Only add waypoints when absolutely necessary! For example, both of these create an S-curve, but the first one is better. When you use fewer control points, the robot will generally move more smoothly.

![Few control points](auton_images/few_control_points.png) ![Many control points](auton_images/many_control_points.png)

- When you start tuning your competition paths, set your max speed and acceleration as high as you'll need it. Every time you change those values, you will likely need to re-tune the path afteward. SDS Mk4i L2 modules have a max velocity of 4-4.25 meters per second, and your acceleration can be slightly higher than the max speed if necessary.

- Related to the previous-- Slow is smooth, and smooth is fast. See [Team 2056's autonomous routine](https://www.youtube.com/watch?v=bj57RjjBYR0&ab_channel=rZhov) in 2023. Reduce jerkiness by reducing the max acceleration.

- **Align the robot methodically at the start of every trial**. When possible, align the robot against a wall or barrier. Physically align all swerve modules before each trial. Make sure that your re-zeroing process is repeatable and consistent.
<details>
    <summary>More info</summary>
    In 2023, the Arm was particularly finnicky since the 3 joints all had some mechanical backlash. The wrist could wiggle by ~20 degrees without the encoder detecting any change. So, when zeroing the arm, we needed to ensure that the claw was on the correct "side" of the dead zone, or else the wrist would be zeroed inconsistently.
    To zero the arm, we placed it in the `STOWED` state (claw facing outwards), let gravity pull the joints downward, then restarted code. Once all joints gave a `HealthState` of `GREEN`, we could pre-load the cone and rotate the Wrist to the `STARTING` state inside the frame perimeter.
    These extra steps increased consistency between trials and at competitions.
</details>


- Tape down carpet seams. See [2023 Auton Testing (2:28)](https://youtu.be/RTX3hRpmB8g?t=148)

- Turn less, when possible. Turning often introduces skew with a Swerve drive, and is generally inconsistent with a Tank drive. Utilize pass-through or pass-over when possible. See [670's 2022 Auto](https://youtu.be/tAk0Vtfeh-c) for an example of pass-through, and [971's 2023 auto](https://youtu.be/9yi3DPg4Ki0) for an example of pass-over. [254's 2018 auton](https://youtu.be/pfhBCb6bXpE) utilized pass-through to place 4 cubes on the Switch and was a major contributor to their undefeated season.

## Resources
