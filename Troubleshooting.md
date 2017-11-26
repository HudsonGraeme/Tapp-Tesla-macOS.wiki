# Installation #

1. Installer says "Failed"
    * File an issue and include relevant data such as:
        + Any logs you can find
        + Mac version, model
        + Any other significant data

2. Unidentified developer warning
    * Click 'Okay' on the warning
    * Open System Preferences
    * Navigate to the Security and Privacy preference pane
    * On the bottom of the window, you should see a button labeled "Open Anyway"
    * Click the button and enter your password
    * Launch the app and click open

3. The application "Tapp" cannot be opened, you should move it to the trash.
    * Do not press enter or click "Move to trash"
    * Press cancel, and do one of two things:
        + Open terminal, paste in `xattr -cr ` *With the space*
        + Find Tapp.app and drag it into the Terminal window
        + Your input will now look similar to: `xattr -cr /Users/Username/Downloads/Tapp.app`
        + Press enter
    * Or
        + [Download the installer (Clickable)](https://github.com/HudsonGraeme/Tapp-Tesla-macOS/releases/download/1.5i/TappInstaller.zip)
        + [Read the installation instructions (letter by letter if possible)](https://github.com/HudsonGraeme/Tapp-Tesla-macOS/wiki/Starting-and-logging-in)