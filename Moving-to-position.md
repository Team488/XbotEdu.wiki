The idea is we have an autonomous mode for the robot that requires it to drive forward to a very specific position at the start of the match (into a small scoring area). In order to help with this, we have a distance sensor that you can read that will tell you how far you've traveled since the start of the match. 

This will be one of the first challenges that require you to write a slightly more complicated command!

* Command: /EduBot/src/xbot/edubot/subsystems/drive/commands/DriveToPositionCommand.java
* Unit test: /EduBot/tests/xbot/edubot/DriveToPositionCommandTest.java

In order to get the current distance that your robot has traveled you can do <code>pose.getPosition()</code> using the distanceSensor on the <code>PoseSubsystem</code>. This sensor starts at 0 at the beginning of the match and will track how far the robot has moved forwards/backwards in total.

'''note''': It's important the understand the physical aspects of the robot being programmed.

'''note''': The robot keeps going even after the no more power is applied to the motor! To stop the robot power must be applied in reverse. This is a feature of the electric motors used in the robot. If the robot had brakes these could be applied instead. 



I suggest that you think through the problem yourself for a few minutes and try some attempts on your own. After you've experimented a bit, watch this video:
https://www.youtube.com/watch?v=4Y7zG48uHRo

# Use Graphical Tests!  

Unlike the earlier challenges, we have a nice visualizer that's easier to read/understand than reading hundreds of log statements.

You can visualize the position of the virtual robot as your code is running using the visualization utility. To run it on VScode, find the <code>main()</code> method in '''LinearTestVisualizer.java''' and above it, click Run. When the window opens, you can use the slider on the right hand side to control the simulation speed.

# Next Steps 
Continue with the next curriculum challenge: [[Rotating to a target orientation|Rotating-to-orientation]]

