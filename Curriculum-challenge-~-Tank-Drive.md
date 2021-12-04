
Your goal is to write a program that will allow you to drive a robot with “Tank drive”, a simple but common drive system. “Tank drive” is when you have a robot you move with 2 joysticks, where the y-axis (vertical) of each joystick controls the left and right side of the robot’s drive motors respectively. This is how big military tanks work (hence the name). 

You can watch a small, two-wheeled example of tank drive [here](https://www.youtube.com/watch?v=i-JHGbDN4GA&ab_channel=PhiEducation).

When using two joysticks to control a tank drive robot: 

* To go forward, push both sticks forward 
* To turn left, push the left stick backwards and the right stick forward

The robot you will be programming will have the following configuration (as viewed from above): 

[[images/Tank-drive.png]]

== How do we make robots do things? ==

Robots are complicated, involving a lot of work in the Design, Mechanical, Electrical, and Computer aspects of engineering. As part of the programming team, we're responsible for this last part.

Since the robot is complicated, we use a well-known "architecture" (way of controlling a robot) that a lot of other teams use. Now's a great time to take a moment to read more about this [[Programming Robot Architecture]] before continuing. Go ahead, we'll wait.

When working on the curriculum, you'll only have to work with '''Subsystems''' and '''Commands'''. The test cases will run your '''Commands''' on your '''Subsystems'''.

There's one more important robot part that isn't really a part of the robot at all - the ''OperatorInterface''. This is a fancy name for some joysticks and buttons connected to a laptop. Here is an example:
* http://604robotics.com/wordpress/wp-content/gallery/2014-san-diego-regional/IMG_6509.jpg

The OperatorInterface contains objects that represent all those joysticks and buttons and switches and such. If you want the robot to respond to human input, you need to use it in your code.

== What you'll be doing ==
There are 3 Java class files that you'll be interacting with:
* DriveSubsystem, which tells the robot how to actually move.
* TankDriveWithJoysticksCommand, which translates user input ("I want to turn left") into instructions that the DriveSubsystem can understand.
* TankDriveTest, which will test if your Command and Subsystem properly translate user input into robot action.

Let's take a look at these three classes in more detail.

=== DriveSubsystem ===
Open up the DriveSubsystem file in VSCode. (<code>src/main/java/competition/subsystems/drive/DriveSubsystem.java</code>)

It has two major sections. The first is where we declare what "things" this Subsystem is in control of. In this case, the Subsystem is responsible for two motors (referred to as XCANTalon):

<pre>
	public XCANTalon frontLeft;
        public XCANTalon frontRight;
</pre>

The second is the "constructor", where the Subsystem actually takes ownership of ports on the robot:

<pre>
    @Inject
    public DriveSubsystem(CommonLibFactory factory, ElectricalContract electricalContract) {
        log.info("Creating DriveSubsystem");
        // instantiate speed controllers and sensors here, save them as class members

        this.frontLeft = factory
                .createCANTalon(new CANTalonInfo(1, true, FeedbackDevice.CTRE_MagEncoder_Absolute, true, simulatedEncoderFactor));
        this.frontRight = factory
                .createCANTalon(new CANTalonInfo(2, true, FeedbackDevice.CTRE_MagEncoder_Absolute, true, simulatedEncoderFactor));

        frontLeft.createTelemetryProperties(this.getPrefix(), "frontLeft");
        frontRight.createTelemetryProperties(this.getPrefix(), "frontRight");

        this.register();
    }
</pre>

The robot has a certain number of physical ports, and we can attach one motor to each. In the paint diagram above, you can see that the robot's front left motor is plugged into port #1. In the code, the frontLeft XCANTalon is assigned to factory.createCANTalon(1). This is not a coincidence. =]

=== TankDriveWithJoysticksCommand ===
Open up the TankDriveWithJoysticksCommand file in VSCode. (<code>src/main/java/competitions/subsystems/drive/commands/TankDriveWithJoysticksCommand.java</code>)

It has three major sections.
* What this Command has access to.
* What this Command will do the very first time it is called.
* What this Command will do 20x a second until it is finished.

==== What this Command has access to ====

<pre>
    @Inject
    public TankDriveWithJoysticksCommand(DriveSubsystem driveSubsystem, OperatorInterface oi) {
        drive = driveSubsystem;
        operatorInterface = oi;
        this.addRequirements(drive);
    }
</pre>

This Command knows about two entities:
* DriveSubsystem: (we've covered this above)
* OperatorInterface: A class that has all the user input devices, like Joysticks and buttons.

==== What this Command will do the first time it is called ====
<pre>
    @Override
    public void initialize() {
        // This code is run one time, right when the command is started.
        // You don't need to write any code here for this exercise.
    }
</pre>

Right now, this is empty - so when this Command is called for the first time, it will just do nothing.

==== What this command will do 20x a second until it is finished ====

<pre>
    @Override
    public void execute() {
               // Execute command 20x a second until it is finished
    }
</pre>

Execute: what the robot does 20 times a second until it is told to stop. Eventually you will fill this in with the logic that translates user input (via joysticks and buttons) into instructions for the DriveSubsystem.

=== TankDriveTest ===
Open up the TankDriveTest file in VSCode. (<code>src/test/java/competition/subsystems/drive/TankDriveTest.java</code>)

This file contains a few simple tests of your code. It will send inputs into the TankDriveWithJosticksCommand (by manipulating fake joysticks) and call Initialize and Execute. Then it will read the output of the fake motors in the DriveSubsystem to see if they are moving in the expected way.

You won't need to modify any of the code in here, but you should know how to run the tests. There are a number of ways to do that, but any easy way is as follows:
* Have the file open.
*There will be a "Run Test"/"Debug Test" above public void, click "Run Test"
*If output hasn't popped up, press CTRL ~ and click the Output tab, and click on "Tasks" on the far right and select Java Test Runner

[[images/Tank_drive.png|700px]]

These tests will not pass initially. It is your job to modify TankDriveWithJoysticksCommand and DriveSubsystem to make the tests pass.

=== Implement tank drive ===

Now it’s time to start writing some Java code to make your new tank drive project actually do something. If you get really stuck, take a look at this page: [[Tank Drive Solution]].

The DriveSubsystem needs to know how to drive like a tank. You'll need to fill in code for the method "tankDrive" so that it takes in two values (how much left power, and how much right power) and tells the motors what to do based on it. Some useful tips:
* Motors can be told to spin by calling XCANTalon.simpleSet(double value). An example would be: "frontLeft.simpleSet(0.5)". This would set the front left motor to run at 50% power.
** The minimum value (full reverse) is -1. The maximum value (full forward) is 1. 0 means "stop."


The TankDriveWithJoysticksCommand needs to get values from the human and then tell the DriveSubsystem what to do. Some useful tips:
* The fake human in the test is going to use the Left joystick and the Right joystick located in the OperatorInterface.
* The joysticks have axes: http://a54.idata.over-blog.com/1/27/40/16/Evolution-joystick/Joystick-XYZ.png.
* When the fake human presses forward on the joystick, they expect the robot to go forward.
* The maximum value for a joystick axis is +1, and the minimum value is -1, with 0 being "not pushed along this axis."

== Saving your code ==

Now that we have some new code created, we want to check it into the git repository and push it up to the central server. This way, if you ever use a different laptop you can keep working on the same code! Or if you make a mistake you can go back in time to a previous version of the code.

# Open ‘SmartGit’
# Click on ‘Git flow’ on the top bar
# If this is the first time you’ve done so, it will ask you to configure it, just hit okay to accept the defaults and then press the ‘Git flow’ button again
# This will create a new ‘feature’ which is a branch for you to work on that won’t affect anyone else. Name your feature something useful like ‘Tankdrive’
# Click ‘Commit’ on the top bar and write a message about the files you’re checking in. Something like “initial checkin of tankbot project”.
# Once your message is typed, click ‘Commit and push’. This will push up the new branch you created to the main github repository so you could ‘pull’ the changes back down on another machine.

== Extra Learning ==

=== Deploying code to the Robot ===

Once you’re ready to test your code on a real robot (and you have access to a real robot), follow these steps:

==== Configure Eclipse with the team number for our robot ====

# Navigate to the WPI lib preferences screen
## For Windows: Window-&gt;Preferences-&gt;WPILib Preferences
## For Mac: Windows-&gt;Preferences-&gt;WPILib Preferences
# Set ‘Team number’ to ‘488’
# Click ‘Ok’

To deploy the code:

<ol start="0" style="list-style-type: decimal;">
<li>Make sure the robot is on!</li>
<li>Connect your laptop to robot wifi: usually ‘488 2012’</li>
<li>Run ‘FRC driver station’. This should have been installed when you installed the FRC 2015 Update Suite.</li>
<li>Deploy project using Eclipse by clicking the big play button near the top. If asked, select ‘WPILib Java Deploy’</li>
<li>Deployment should take less than a minute. Afterwards, the driver station should report that the robot has code on it! Yay!</li></ol>

=== Testing tank drive on the real robot ===

# Place robot on top of blocks
# Enable robot using the Driver Station
# Place a finger on enter, so that you are able to stop the robot if things goes wrong
# Test driving using joysticks (move each joystick one at a time forward/backwards a little and make sure the all the wheels move as you would expect). It’s very common for certain motors to be backwards from what you expected and you need to adjust the program to handle it.

== Next Steps ==

Continue with the next curriculum challenge: [[Curriculum challenge ~ Altering Tank Drive|Altering Tank Drive]]

 
