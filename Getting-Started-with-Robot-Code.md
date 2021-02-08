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
The first thing we need to do with the Joystick class is import it into our code so that our code can find it.  To do this, scroll to the top of `Robot.java`, and add a new import line.  The proper path to import can be found at the top of the Javadoc.  The very first line tells us that the `Joystick` class is packaged inside `edu.wpi.first.wpilibj`.  So, our final import line is: `import edu.first.wpilibj.Joystick;`.  Add this line to your code.

## Instantiating
We need to create an instance of the `Joystick` class in order to use it.  We can find out what arguments the instance requires in the Javadoc, under `Constructor Summary`.  Here, we find that we can construct an instance using the syntax `Joystick(int port)`.  The port number is a construct used by the driver station to differentiate different Joysticks.  Here, we will use port 0, which gives us the following line to instantiate a Joystick: `Joystick driverJoystick = new Joystick(0);`, where driverJoystick is the name of the Joystick instance.  We want this object to be available to the entire `Robot` class, so we will place it inside the class structure, but outside of any function.

## Reading Axis Data
In order to read data, we will use the `getRawAxis` function of the Joystick.  According to the Javadoc, this function requires an axis argument, and returns a double.  The axis we want to read is 1 (you can determine this by fiddling with the USB tab in driver station), and the returned value is from -1 (full forward) to 1 (full reverse).  We want to read the value of the joystick every loop during the teleoperated period, which leads us to the following code: `double leftJoystickValue = driverJoystick.getRawAxis(1);`.  Add this to the teleopPeriodic function.

## Building Drive Code
Using the Joystick object that was created above, the first thing you need to do is write drive code to read the value of the right side drive axis (this is axis 3 on the controllers we use), and assign it to a variable.  This can be done in one line of code.  Next, we need to take the joystick values we have read, and use them to drive the robot's motors.  You will have to figure out how to do this using [the motor controller's javadoc](https://www.ctr-electronics.com/downloads/api/java/html/classcom_1_1ctre_1_1phoenix_1_1motorcontrol_1_1can_1_1_talon_f_x.html).  You can also use any other documentation that you can find.  I have found [CTRE's documentation page](https://docs.ctre-phoenix.com/en/latest/index.html) extremely helpful, but feel free to google things too.