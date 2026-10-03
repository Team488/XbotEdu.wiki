**Short link:** https://tinyurl.com/xbotsetup

**Please don't skip any steps** during this onboarding process, it always results in pain down the road as we try to figure out which steps you did/didn't do! If you run into any problems at all don't hesitate to reach out to other people on the programming team, we're here to help!

# Account setup
Follow the instructions below to get accounts for the following services.

If you are using a team laptop - create your own user account on the machine. Initially login as the Xbot account, and use that to make your own account.

## GitHub
We store all of our code in git on github. If you aren't familiar with the terms source control or git, read [Git Introduction](Git-Introduction).

1. If you don't already have one, sign up for an account at https://github.com/signup
1. Ask someone on the programming team (including students) to add your account to the [Team 488 organization](https://github.com/Team488).
1. You'll get an invite by email to join the organization. You have to click the link in this email to join Team488 on GitHub.

## Slack
Slack is a chat tool and we use it as our primary communication tool. To get an invite to the XBOT workspace, ask one of the programming mentors and give them your email address.

https://xbot.slack.com/

Once you're in, join the [#programming](https://xbot.slack.com/archives/C03CS03M6) channel for programming-specific discussions and announcements.

# Software Install
If you're borrowing a laptop from the team it might already have some of the required software on it, ask someone to help you figure out what's missing.

A quick sanity check is to search your machine for "AdvantageScope" and look for a version with the current year (for example `AdvantageScope (WPILib) 2026`). If it's there, you're probably good for this year.

## Install GitHub Desktop

1. Go to https://desktop.github.com/ and click the "Download for Windows" button.
1. Run the installer. It won't ask any questions. It will open GitHub Desktop when it's done.
1. Click "Sign in to Github.com" and sign in with your account.

## Installing/Updating FRC Game Tools
*It is recommended to uninstall any previous FRC related files according to the instructions*

**On a Mac?** The FRC Game Tools are Windows-only - read [Setting up QDriverStation for Macs](Setting-up-QDriverStation-for-Macs) instead.

Go here and follow the instructions: https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html

- When installing the FRC Game Tools, you'll be prompted to login. Go ahead and create a new account. You can set Organization to team488.
- Update in the National Instruments app when prompted.

## Installing WPILib Tools
***Note:** It is easy to miss a step here, read the instructions carefully!*

For Windows: [Go here](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html)
1. Follow the **WPILib Installation Guide** steps.
1. The guide sends you to the [WPILib releases page on GitHub](https://github.com/wpilibsuite/allwpilib/releases) to download the installer. Scroll down to the "Assets" section of the newest release and choose the installer for your operating system, then continue following the guide.
1. Download and run the WPILibInstaller, it will prompt you to select All Users or Current User, select either.
1. There will be checkboxes signaling whether or not you have the required files. If greyed out and checked it means it is installed, otherwise the installer will install what you need.

Once you hit the "Post-Installation" step in the WPILib Installation Guide, you can stop.

## Installing and Configuring IntelliJ

1. Check the [FRC plugin version page](https://plugins.jetbrains.com/plugin/9405-frc/versions) to find the most recent compatible version of IntelliJ. The FRC plugin is useful, but sometimes lags behind the latest version of IntelliJ, so note the newest IntelliJ version it supports before downloading.
1. Download that version from the [IntelliJ versions page](https://www.jetbrains.com/idea/download/other/). Make sure you select "Community Edition" if given the option.
1. Run the installer. The default settings in the installer should work fine.
1. Launch IntelliJ Community.
1. Find the plugins tab and install the following plugins: [FRC](https://plugins.jetbrains.com/plugin/9405-frc), [CheckStyle-IDEA](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea), [VSCode Keymap](https://plugins.jetbrains.com/plugin/12062-vscode-keymap) (optional, but recommended).
1. Restart IntelliJ.
1. From the Welcome screen on the Projects tab, find the link to Configure FRC Team Number. Enter 488 in the dialog box and save the team number.
1. From the Welcome screen, on the Customize tab, select VSCode under Keymap (optional, but recommended).

## Installing Device Programming Tools

Rev Hardware Client and Phoenix Tuner X are programs used to set up motor controllers and other similar devices. Not everyone needs to use these, but they can be helpful to have if you are working on bringing up a brand new robot.

1. Go to [the REV Hardware Client 2 instructions](https://docs.revrobotics.com/rev-hardware-client-2) and follow the installation instructions.
1. Install Phoenix Tuner X from the [Microsoft Store](https://apps.microsoft.com/detail/9nvv4pwdw27z?hl=en-US&gl=US).

# Next steps

If you're new to the team, work through the XbotEdu curriculum next: [Setting up your environment](Curriculum-challenge-~-Setting-up-your-environment).