**Please don't skip any steps** during this onboarding process, it
always results in pain down the road as we try to figure out which steps
you did/didn't do! If you run into any problems at all don't hesitate to
reach out to other people on the programming team, we're here to help!

# Account setup

Follow the instructions below to get accounts for the following
services.

## Team laptop

If you are using a team laptop - **create your own user account on the
machine**. Initially login as the Xbot account, and use that to make
your own account.

## GitHub

We store all our code using version control software called Git. A
central copy of each code project is hosted on a service called GitHub,
to make it easier to coordinate and collaborate with the rest of the
programming team. If you aren't familiar with the terms "source control"
or "Git", read
<a href="Git_Introduction" class="wikilink" title="Git Introduction">Git
Introduction</a> and then ask a mentor if you have further questions.

1.  If you don't already have a GitHub account, [sign
    up](https://github.com/signup) for one.
2.  Ask a programming mentor to add your GitHub account to the [Team 488
    organization](https://github.com/Team488) on GitHub.
3.  GitHub will send by email an invitation to join the GitHub
    organization. You have to click the link in this email to join the
    Team488 organization and get increased access to the team's code and
    other resources on GitHub.

## Slack

Slack is a chat tool that XBOT Robotics uses organization-wide as the
primary team communication tool. You should already have an account in
the [XBOT Slack workspace](https://xbot.slack.com/), and should check
and read messages regularly. If you don't have an account, let a mentor
know ASAP and they will send an invite to an email address you provide.

Once Slack is set up on your devices, make sure you join the
[#programming](https://xbot.slack.com/archives/C03CS03M6) channel for
programming discipline-specific discussions and announcements.

# Maybe stop here

If you are using a shared team laptop, it's possible this software is
already set up on it and you don't need to do it again. The quick test
is see if there's a program called "2024 WPILib VS Code" on the computer
or not. If it's there skip the rest of this page.

## Install GitHub Desktop

1.  Go to <https://desktop.github.com/> and click the "Download for
    Windows" button.
2.  Run the installer. It won't ask any questions. It will open GitHub
    Desktop when it's done.
3.  Click "Sign in to Github.com" and sign in with your account.

## Installing VSCode and support tools

***Note:** It is easy to miss a step here, read the instructions
carefully!*

Go here:
<https://docs.wpilib.org/en/latest/docs/getting-started/getting-started-frc-control-system/wpilib-setup.html>

1.  Follow the **WPILib Installation Guide** steps.
2.  When in [GitHub](https://github.com/wpilibsuite/allwpilib/releases)
    to download your appropriate installers, scroll down until you reach
    "assets" and choose your appropriate installer. Continue following
    the Instructions.
3.  Download and run the WPILibInstaller, it will prompt you to select
    All Users or Current User, select either.
4.  There will be checkboxes signaling whether or not you have the
    required files. If greyed out and checked it means it is installed,
    otherwise the installer will install what you need.
5.  If you do not have VSCode (Visual Studio Code) click the button that
    says: "Select/Download VS Code" then, if you have the OfflineVsCode
    zip, press "select Existing Download" and point the directory
    towards it (you don't have to unzip the file), if not click the
    button that says: "Download".
6.  After you press "Execute Install" the Install should take about 5
    minutes.
7.  After you're finished, run VSCode from the new icon that is created
    on your desktop after restarting your computer.
8.  Go into the Extensions tab by either clicking the square icon *(see
    example on the right)* on the left ribbon, or by pressing
    CTRL+SHIFT+X.
    <a href="images/Vscode-extensions-icon.png" class="wikilink"
    title="thumb">thumb</a>
9.  Enter `vscjava.vscode-java-test` into the search box, and select
    Java Test Runner.
10. Click on the "Install" button.

## Installing and Configuring IntelliJ

1.  Check the [FRC plugin version
    page](https://plugins.jetbrains.com/plugin/9405-frc/versions) to
    find the most recent compatible version of IntelliJ. The FRC plugin
    is useful, but sometimes lags behind the latest version of IntelliJ.
    Once you find the most recent supported IntelliJ version number,
    take note of it so you know what version to download in the next
    step.
2.  Go to the [IntelliJ versions
    page](https://www.jetbrains.com/idea/download/other/) to download
    the correct version of the IntelliJ installer. Make sure you select
    "Community Edition" if given the option. There may be multiple
    download formats available; on Windows, use the \`.exe\` installer
    unless you have a reason not to.
3.  Run the installer. The default settings in the installer should work
    fine.
4.  Launch the IntelliJ app (it may be listed as "IntelliJ Community").
5.  Find the plugins tab and install the following plugins:
    *  [FRC](https://plugins.jetbrains.com/plugin/9405-frc)
    *  [CheckStyle-IDEA](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea)
    *  [VSCode
        Keymap](https://plugins.jetbrains.com/plugin/12062-vscode-keymap)
        (optional, but recommended).
6.  Restart IntelliJ to load the new plugins.
7.  From the Welcome screen, on the Projects tab, find the link
    "Configure FRC Team Number". Enter 488 in the dialog box and save
    the team number.
8.  From the Welcome screen, on the Customize tab, select VSCode under
    Keymap (optional, but recommended).
