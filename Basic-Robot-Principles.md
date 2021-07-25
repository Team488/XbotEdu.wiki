# Overview 

Under "Edubot" go to "src" ---> "test" --->"edubot" ---> "basic_understanding", there is a test class called ObserveHowCommandsWork. This class is meant for you to run each test individually, watch the Test Runner Output Log, and then view the associated code to get a basic understanding of how the robot command system works.

Feel free to modify any of the code or play around - these classes are just meant to help you, and aren't used anywhere else in the curriculum.


# How to actually run tests 

With the test class open (in our case, AObserveHowCommandsWork.java), click "Run Test"

note: you may need to wait a minute or two for the "Run Test" command to show up.

It will run all the tests in that class. To run just one test at a time, scroll down to the specific test and click "Run Test"

# A_ObserveHowCommandsWork 

This test uses xbot.edubot.basic_understanding.ExampleCommand.java. You'll see a command get started, and then executed 10 times.

# B_ObserveChatter 

This test uses xbot.edubot.basic_understanding.ChatCommandThatEnds. You'll see a command get started, executed a number of times, and then end itself, even though the scheduler keeps running.

# C_ObserveFightingCommands 

This test uses xbot.edubot.basic_understanding.CommandA and xbot.edubot.basic_understanding.CommandB. Both of these commands "require" xbot.edubot.basic_understanding.ExampleSubsystem, and so the scheduler prevents both of them from running at the same time; the command that starts later will "win."

# Next Steps 
Continue with the next curriculum challenge: [[Curriculum:Tank_Drive|Tank Drive]]

