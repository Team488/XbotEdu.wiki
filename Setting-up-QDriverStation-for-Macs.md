The FRC Game Tools are Windows-only, so you can't install them on a Mac. The tool from that bundle we use most often is the **FRC Driver Station** - the program that enables and disables the robot. QDriverStation is a third-party replacement for it that does run on macOS.

> [!NOTE]
> QDriverStation is unofficial. It's fine for working on the robot at home or in the shop, but at competition we use the official FRC Driver Station on a Windows laptop.

1. Download the Mac zip file from the [QDriverStation v21.04 release](https://github.com/FRC-Utilities/QDriverStation/releases/tag/v21.04). (April 2021 is still the newest release - that's expected, not a mistake.)
2. Open the zip in Finder. It should unzip into an application.
3. Click the application to open it. macOS will likely refuse, saying it can't check the app for malicious software. To get past that:
   - Move `QDriverStation.app` into your **Applications** folder.
   - Open Terminal and run:

     ```
     xattr -d com.apple.quarantine /Applications/QDriverStation.app
     ```

It should now open normally.
