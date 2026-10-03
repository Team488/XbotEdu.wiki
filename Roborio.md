The RoboRIO is the robot's main computer - the large gray square bolted to the robot. The code you write gets deployed onto it, and it runs that code while the robot is operating. Motor controllers, sensors and the radio all connect back to it.

![](images/Roborio.jpg)

## Dimensions

5.75 in x 5.75 in

## Connecting to it

There are two ways to reach the RoboRIO from your laptop:

- **USB** - plug a USB A to B cable into the RoboRIO. Its address is `172.22.11.2`.
- **Wifi** - join the robot's network (ours have 488 in the name). Its address is `10.4.88.2`. The `4.88` comes from our team number, 488.

You can check that a connection is working by running `ping 172.22.11.2` (or `ping 10.4.88.2`) from a command prompt. See [[Curriculum challenge ~ Running XbotEDU on a Real Robot|Running XbotEDU on a Real Robot]] for the full walkthrough.

## Getting code onto it

From IntelliJ, select the "Build & Deploy Robot" launch configuration and run it. The FRC Driver Station will then report that the robot has code.

## More information

- [WPILib: RoboRIO information](https://docs.wpilib.org/en/stable/docs/software/roborio-info/index.html)
- [WPILib: status light reference](https://docs.wpilib.org/en/stable/docs/hardware/hardware-basics/status-lights-ref.html) - what the lights on the RoboRIO and other devices mean
