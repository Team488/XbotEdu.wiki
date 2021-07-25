
Your goal is to write a program that will allow you to drive a robot with “Tank drive”, a simple but common drive system. “Tank drive” is when you have a robot you move with 2 joysticks, where the y-axis (vertical) of each joystick controls the left and right side of the robot’s drive motors respectively. This is how big military tanks work (hence the name). 

For example: 

* To go forward, push both sticks forward 
* To turn left, push the left stick backwards and the right stick forward

The robot you will be programming for will have the following configuration (as viewed from above): 

[
As you can see, there are 4 drive motors (1 per wheel) and they are connected to PWM channels 1-4 as illustrated.


# How do we make robots do things? 

Robots are complicated, involving a lot of work in the Design, Mechanical, Electrical, and Computer aspects of engineering. As part of the programming team, we're responsible for this last part.

Since the robot is complicated, we use a well-known "architecture" (way of controlling a robot) that a lot of other teams use. Now's a great time to take a moment to read more about this [[Programming Robot Architecture]([File:tank-drive.png]])] before continuing. Go ahead, we'll wait.

When working on the curriculum, you'll only have to work with '''Subsystems''' and '''Commands'''. The test cases will run your '''Commands''' on your '''Subsystems'''.

There's one more important robot part that isn't really a part of the robot at all - the ''OperatorInterface''. This is a fancy name for some joysticks and buttons connected to a laptop. Here is an example:
* http://604robotics.com/wordpress/wp-content/gallery/2014-san-diego-regional/IMG_6509.jpg

The OperatorInterface contains objects that represent all those joysticks and buttons and switches and such. If you want the robot to respond to human input, you need to use it in your code.

FIRST also has a great page that explains the Command pattern: https://wpilib.screenstepslive.com/s/3120/m/7952/l/105519-what-is-command-based-programming

# What you'll be doing 
There are 3 Java class files that you'll be interacting with:
* DriveSubsystem, which tells the robot how to actually move.
* TankDriveWithJoysticksCommand, which translates user input ("I want to turn left") into instructions that the DriveSubsystem can understand.
* TankDriveTest, which will test if your Command and Subsystem properly translate user input into robot action.

Let's take a look at these three classes in more detail.

## DriveSubsystem 
Open up the DriveSubsystem file in VSCode. (/EduBot/src/xbot/edubot/main/subsystems/drive/DriveSubsystem.java)

It has two major sections. The first is where we declare what "things" this Subsystem is in control of. In this case, the Subsystem is responsible for a distance sensor, a heading sensor, and four motors (referred to as XCANTalon):

<pre>
	public MockDistanceSensor distanceSensor;
	public MockHeadingSensor gyro;

	public XCANTalon frontLeft;
        public XCANTalon frontRight;
        public XCANTalon rearLeft;
        public XCANTalon rearRight;
</pre>

The second is the "constructor", where the Subsystem actually takes ownership of ports on the robot:

<pre>
	@Inject
	public DriveSubsystem(WPIFactory factory) {
		// instantiate speed controllers and sensors here, save them as class members
	        distanceSensor = new MockDistanceSensor();
                gyro = new MockHeadingSensor();
        
                frontLeft = factory.createCANTalon(1);
                rearLeft = factory.createCANTalon(3);
                frontRight = factory.createCANTalon(2);
                rearRight = factory.createCANTalon(4);
	}
</pre>

The robot has a certain number of physical ports, and we can attach one motor to each. In the paint diagram above, you can see that the robot's front left motor is plugged into port #1. In the code, the frontLeft XCANTalon is assigned to factory.createCANTalon(1). This is not a coincidence. =]

## TankDriveWithJoysticksCommand 
Open up the TankDriveWithJoysticksCommand file in VSCode. ( /EduBot/src/xbot/edubot/subsystems/drive/commands/TankDriveWithJoysticksCommand.java)

It has three major sections.
* What this Command has access to.
* What this Command will do the very first time it is called.
* What this Command will do 20x a second until it is finished.

### What this Command has access to 



<pre>
    @Inject
    public TankDriveWithJoysticksCommand(DriveSubsystem driveSubsystem, OperatorInterface oi) {
        drive = driveSubsystem;
        operate = oi;
        this.requires(drive);
    }
</pre>

This Command knows about two entities:
* DriveSubsystem: (we've covered this above)
* OperatorInterface: A class that has all the user input devices, like Joysticks and buttons.

### What this Command will do the first time it is called 


<pre>
	@Override
	public void initialize() {
              // This code is run one time, right when the command is started.
		
	}
</pre>

Right now, this is empty - so when this Command is called for the first time, it will just do nothing.

### What this command will do 20x a second until it is finished 



<pre>
    @Override
    public void execute() {
               // Execute command 20x a second until it is finished
    }
</pre>

Execute: what the robot does 20 times a second until it is told to stop. Eventually you will fill this in with the logic that translates user input (via joysticks and buttons) into instructions for the DriveSubsystem.

## TankDriveTest 
Open up the TankDriveTest file in VSCode. (/EduBot/src/tests/xbot/edubot/TankDriveTest.java)

This file contains a few simple tests of your code. It will send inputs into the TankDriveWithJosticksCommand (by manipulating fake joysticks) and call Initialize and Execute. Then it will read the output of the fake motors in the DriveSubsystem to see if they are moving in the expected way.

You won't need to modify any of the code in here, but you should know how to run the tests. There are a number of ways to do that, but any easy way is as follows:
* Have the file open.
*There will be a "Run Test"/"Debug Test" above public void, click "Run Test"
*If output hasn't popped up, press CTRL ~ and click the Output tab, and click on "Tasks" on the far right and select Java Test Runner

[drive.PNG|700px]([File:Tank)]

These tests will not pass initially. It is your job to modify TankDriveWithJoysticksCommand and DriveSubsystem to make the tests pass.

## Implement tank drive 

Now it’s time to start writing some Java code to make your new tank drive project actually do something. If you get really stuck, take a look at this page: [Drive Solution]([Tank)].

The DriveSubsystem needs to know how to drive like a tank. You'll need to fill in code for the method "tankDrive" so that it takes in two values (how much left power, and how much right power) and tells the motors what to do based on it. Some useful tips:
* Motors can be told to spin by calling XCANTalon.simpleSet(double value). An example would be: "frontLeft.simpleSet(0.5)". This would set the front left motor to run at 50% power.
    * The minimum value (full reverse) is -1. The maximum value (full forward) is 1. 0 means "stop."


The TankDriveWithJoysticksCommand needs to get values from the human and then tell the DriveSubsystem what to do. Some useful tips:
* The fake human in the test is going to use the Left joystick and the Right joystick located in the OperatorInterface.
* The joysticks have axes: http://a54.idata.over-blog.com/1/27/40/16/Evolution-joystick/Joystick-XYZ.png.
* When the fake human presses forward on the joystick, they expect the robot to go forward.
* The maximum value for a joystick axis is +1, and the minimum value is -1, with 0 being "not pushed along this axis."

# Saving your code 

Now that we have some new code created, we want to check it into the git repository and push it up to the central server. This way, if you ever use a different laptop you can keep working on the same code! Or if you make a mistake you can go back in time to a previous version of the code.

* Open ‘SmartGit’
* Click on ‘Git flow’ on the top bar
* If this is the first time you’ve done so, it will ask you to configure it, just hit okay to accept the defaults and then press the ‘Git flow’ button again
* This will create a new ‘feature’ which is a branch for you to work on that won’t affect anyone else. Name your feature something useful like ‘Tankdrive’
* Click ‘Commit’ on the top bar and write a message about the files you’re checking in. Something like “initial checkin of tankbot project”.
* Once your message is typed, click ‘Commit and push’. This will push up the new branch you created to the main github repository so you could ‘pull’ the changes back down on another machine.

# Extra Learning 

## Deploying code to the Robot 

Once you’re ready to test your code on a real robot (and you have access to a real robot), follow these steps:

# Next Steps 

Continue with the next curriculum challenge: [Tank Drive](Altering)

