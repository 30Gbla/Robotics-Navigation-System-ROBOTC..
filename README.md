# Robotics Navigation System (ROBOTC)

This is a school robotics project using ROBOTC and LEGO Mindstorms, submitted on 20 January 2026. It explores how a robot can respond to sensor readings and control its motors.

## Source code

[PartC.c](source/PartC.c) is the original school exercise file. It uses the EV3 REMBOT configuration in ROBOTC.

The file contains four exercises. The first three are retained as comments, and the fourth is the active program.

| Exercise | Purpose | Status in the file |
| --- | --- | --- |
| 1 | Move forward and stop when red is detected | Commented |
| 2 | Stop at red, wait for green and count three intersections | Commented |
| 3 | Stop when the sonar detects an object nearby, then continue when clear | Commented |
| 4 | Adjust the left and right motors according to reflected light | Active |

The active exercise uses a reflected-light threshold of 20 and changes the motor speeds depending on the sensor reading. This is a simple way to practise conditions, loops and motor control.

## Project evidence

### ROBOTC simulation

The screenshot shows the Ruins of Atlantis virtual environment and part of a ROBOTC program with left- and right-turn functions. The editor status shows **0 errors and 1 warning** at that point. It is evidence of the original class work, not a compilation result for PartC.c.

![ROBOTC editor and Ruins of Atlantis virtual environment](screenshots/homepage.PNG)

### Physical robot

The photo shows a LEGO Mindstorms EV3 robot in the computer lab.

<img src="screenshots/robotic.jpg" alt="LEGO Mindstorms EV3 robot in the lab" width="520">

## How to run

Open `source/PartC.c` in ROBOTC, select the matching EV3 configuration, and compile before running it with the appropriate robot and sensors. The original source is preserved as supplied. No new hardware run or compile test was performed during this repository update.

## Project history

The coursework was submitted on 20 January 2026 at 21:03. The repository was first published in May 2026. The original [commit history](https://github.com/30Gbla/Robotics-Navigation-System-ROBOTC../commits/main/) and [evidence](screenshots/) have been retained. The source file and corrected documentation were added in December 2026.
