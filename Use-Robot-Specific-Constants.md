# Use Robot Specific Constants

## Setting robot-specific constants (into map)

- See the field hardwareSpecificConstants in 2023 RobotConstants.java (https://github.com/HHS-Team670/2023-Robot/blob/rev3/2023-Robot/src/main/java/frc/team670/robot/constants/RobotConstants.java) for reference. *(for non drivebase robot specific constants)*

- See the field robotSpecificConstants in [MustangLib RobotConstantsBase.java](https://github.com/HHS-Team670/MustangLib/blob/2024/RobotConstantsBase.java) for reference. *(for drivebase robot specific constants)*

### Get MAC Address of robot

- Power on the robot

- Connect to the robot wifi

- Open Driver Station

- Open Console

- The MAC address will be listed near the top

**What am I looking for?**

The Mac address is formatted like “00:80:2F:34:0B:07”

### Didn’t work?

- Are you looking early enough in the log? The Mac Address is printed very soon after a code restart.

- Does the getMacAddress() method exist? See [MustangLib RobotConstantsBase.java](https://github.com/HHS-Team670/MustangLib/blob/2024/RobotConstantsBase.java)

- Is getMacAddress() being called?
