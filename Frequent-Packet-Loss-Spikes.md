# Frequent Packet Loss Spikes

## Symptoms:
- The robot does not respond to commands and is overall non-responsive.

- An example is when the driver reports that the drivebase appears to be ingore their input

## Diagnosis:
1. Check the log files for packet loss (it shows up as an orange bar on the graph)

2. Check the log files for any loop over run errors.

3. Find any subsystems that are running much longer than they should be

4. Look at the code and see if they are being called too often (ex: running leds every iteration rather than when neccessary)


**Note: The following are temporary solutions, you should probably attempt to resolve the issue permanently as well.** 

## Temporary Solution 1: Kill FRC_NetCommDaemon:
1. Open a terminal or command line and SSH into the robot (ssh admin@10.6.70.2)

2. Run pkill -9 FRC_NetCommDaemon

## Temporary Solution 2: Power Cycle:
1. Power cycling is the slowest and worst solution, but its really to easy to do and will temporarily fix the issue. 


## Example Permanent Solution:
During the 2023 build season we ran into packet loss issues. Later we found that the problem was that the LEDs were updating more frequently than necessary and these frequent updates caused loop overruns and packet loss.
By fixing this we were able to minimize packet loss. (It still popped up occasionally but it significantly easier to deal with. Look at the temporary solution above)