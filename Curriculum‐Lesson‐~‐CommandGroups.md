# Background
In the Command-Based framework xbot uses, complex robot behavior is built by composing smaller, reusable Command classes. When you want a robot to do multiple actions in a specific order or at the same time, you use CommandGroups. 

This often comes up in the context of autonomous mode, where in the first 15s of the match the robot moves on it's own. But also more and more as what the student drivers want to do gets more complicated we use CommandGroups to enable complex actions during the teleoperated period.

# 🧱 Basic Types of CommandGroups 

This will walk you through the different CommandGroup classes.

---

## 1. `SequentialCommandGroup`

Runs commands one after another. Each command must finish before the next starts.

```
new SequentialCommandGroup(
    new DriveForwardCommand(2.0),
    new TurnToAngleCommand(90),
    new ShootCommand()
);
```

---

## 2. `ParallelCommandGroup`

Runs all commands at the same time. The group finishes when **all commands** have finished.

```
new ParallelCommandGroup(
    new DriveForwardCommand(3.0),
    new SpinShooterCommand()
);
```

---

## 3. `ParallelRaceGroup`

Runs all commands at the same time. The group finishes when **any one command** finishes. Remaining commands are interrupted.

```
new ParallelRaceGroup(
    new WaitCommand(5),
    new IntakeCommand()
);
```

---

## 4. `ParallelDeadlineGroup`

Runs all commands at the same time. The group finishes when the **"deadline" command** finishes. Other commands are interrupted.

```
new ParallelDeadlineGroup(
    new WaitCommand(3), // deadline command
    new IntakeCommand(),
    new ConveyorCommand()
);
```

---

# Putting it into practice

Now let's try to tackle some common robot coding challenges with these tools!

Take this [quiz](https://forms.gle/Yt39GZ9DoBDeZ8eo6)


## Next Steps

Congratulations on making it this far! You now know a lot of the concepts you need to program a basic robot.

Next we'll level up your current code solutions using some powerful library features the team has built up, but first you need to learn about some of the techniques we use: [https://github.com/Team488/XbotEdu/wiki/Curriculum-Lesson-~-Factory-Pattern](Curriculum Lesson ~ Factory Pattern) 

