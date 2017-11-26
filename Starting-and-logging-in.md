# Starting and logging in #
***

## Installing the application ##

* Extract the TappInstaller.zip file.
* Inside, you will find two files: `install.command` and `TappInstaller.app`
* Launch `install.command`.
    + [If you get an "Unidentified Developer" message, click this.](https://github.com/HudsonGraeme/Tapp-Tesla-macOS/wiki/Troubleshooting)
* If you are prompted to enter your password, then do so.
* TappInstaller.app should launch automatically and begin installing Tapp.
* If the install displays a message saying success, then Tapp is installed in your Applications folder and ready for launch.
* If the installer fails, then please create an issue, and I'll look into it.

## Starting up for the first time ##
When you launch the application for the first time, you will see a window similar to the one below.
![Tapp-Login](http://apps.carspotter.ca/wp-content/uploads/2017/10/Screen-Shot-2017-10-24-at-9.25.33-PM.png)

You will need to enter either:
* A Username/Email address and password given to you by Tesla.
* An access token that you posses.

This data is saved within Apple's Keychain securely, and used solely to access your vehicle. You can opt out of saving this data between sessions by unchecking "Stay logged in". Be advised, the application will still use keychain to store your information temporarily, and it will destroy any data on quitting if the "Stay logged in" field is unchecked.  

After logging in, a new window will pop up with an image of your vehicle and some basic commands such as remote start, unlock or lock the vehicle's doors, honk the horn and flash the headlamps. A menu on the left can be used to switch between views and functions.