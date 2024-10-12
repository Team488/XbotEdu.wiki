Notable files:

* XbotEdu\src\main\java\competition\subsystems\drive\commands\SwerveDriveWithJoysticksCommand.java
* XbotEdu\src\main\java\competition\subsystems\drive\SwerveDriveSubsystem.java

SwerveDriveWithJoysticksCommand:
* Determine how you want to map a desired X velocity (meters/second), Y velocity (meters/second), and rotational velocity (radians/second) from the gamepad and send it to the `move` method on the SwerveDriveSubsystem.

SwerveDriveSubsystem:
* There is already code to go from ChassisSpeeds to SwerveModuleStates. See the line that sets `desiredSwerveModuleStates` in the `move()` function. `desiredSwerveModuleStates` is an array of 4 `SwerveModuleState`, each of which has a `speedMetersPerSecond` and a `angle` (in radians).