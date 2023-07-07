# Calibrate Shooter
#### Authors: Armaan, Aditi
#### Date: 7/7/23
# Steps
## RPM only, no hood angle change
1. For a given distance, find minimum and maximum RPM to score a game piece

2. Move back by a set increment (30cm back?)

3. Find minimum/maximum RPM to score game piece

4. Go closer/further until the robot is too close/too far and cannot score at all

5. Assume that ideal RPM is halfway between min and max. Graph the Ideal RPM vs. Distance on Desmos

6. Find a regression (could be quadratic, cubic, etc) that best fits the plot

7. Add that regression as a method in code that takes Vision’s distance calculation and outputs an RPM.

   - Refer to the [2022 Shooter](https://github.com/HHS-Team670/2022-Robot/blob/dev/2022-Robot/src/main/java/frc/team670/robot/subsystems/Shooter.java) for more information
