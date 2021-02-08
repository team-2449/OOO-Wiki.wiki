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

# Robot Code Architecture
The main file that will be edited for robot code is `src/main/java/frc/robot/Robot.java`.  There are 10 functions in this file:
 - `robotInit`
 - `robotPeriodic`
 - `autonomousInit`
 - `autonomousPeriodic`
 - `teleopInit`
 - `teleopPeriodic`
 - `disabledInit`
 - `disabledPeriodic`
 - `testInit`
 - `testPeriodic`

These functions correspond to different robot modes:
 - `autonomous*` functions run when the autonomous game period is started
 - `teleop*` functions run when the teleoperated game period is stared
 - `disabled*` functions run when the robot is disabled
 - `test*` functions run when the test game mode is started
 - `robot*` functions run regardless of game mode

Whenever the game mode is switched, the corresponding `*Init` function is run once.  When this function is finished, the corresponding `*Periodic` function is run.  Once this function finishes, it will automatically run again.  This automatically creates a loop, so code within this function is run over and over again as fast as the robot can.

# Reading Controller Data
In FRC, controller data can be read from the driver station using the `Joystick` class.  I find the naming a bit confusing, to be clear, this class covers both the buttons and the sticks (referred to as axes) of a controller.  When you need to implement something new in code (this goes for FRC as well as any other code you ever write), the first place to look is documentation.  Java has a particular documentation format called Javadoc.  Open up the Javadoc for the `Joystick` class [here](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/Joystick.html).

## Importing
