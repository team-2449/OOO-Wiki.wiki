# Creating a new Robot Code Project
This tutorial assumes that you have completed the other code tutorials.  This means that you have a basic understanding of Java, and a full FRC software installation.  Creating a new Robot Code project will set up a template for you to write code in.  In order to create this template:

 - Open VSCode
 - Press `Ctrl+Shift+P` to bring up the command window.
 - Select `WPILib : Create New Project`
 - For `ProjectType` select `TimedRobot`
 - For `Language` select `Java`
 - All other selections will depend on your team number and computer setup, select them appropriately.

After you click `Generate Project`, you will see a new Robot Code window.

# Installing CTRE Libraries
This step only pertains to the use of newer FRC hardware (including the CTRE Falcon Motors/Controller used by y'all at the time of this writing).  In order to use this hardware, we need to install software packages to support it.  Start by installing Phoenix Tuner (CTRE's control software) from [this link](https://github.com/CrossTheRoadElec/Phoenix-Releases/releases/download/v5.18.4.3/CTRE.Phoenix.Framework.v5.18.4.3.zip).  Next, in your new robot code package:

 - Press `Ctrl+Shift+P` to bring up the command window.
 - Select `WPILib : Manage Vendor Libraries`.
 - Select `Install New Libraries`
 - Select `CTRE-Phoenix`