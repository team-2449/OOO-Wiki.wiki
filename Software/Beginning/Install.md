# Installing Software
FRC Programming requires a few pieces of free software.  It is _highly_ recommended that you have some sort of personal laptop to use for programming, preferably one that runs Windows.  Mac and Linux laptops will work, with a few limitations, and are not recommended.  Chromebooks, iPads, or any other laptop alternative will not work.  The [Used ThinkPad Buyers' Guide](https://sites.google.com/view/trueflametech/free-stuff/used-thinkpad-buyers-guide) can help point you to some cheap and durable laptops that are more than capable of FRC programming, as well as normal student tasks.

## Installing Java
Java is the programming platform that will allow you to program FRC robots.  __Do not try to skip this step, unless you know _exactly_ what you are doing.__  We will be using a different version of Java than the one that is probably already on your computer.

1. Head to [this link](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
2. Download the Java installer appropriate for your system, and run it.
3. Walk through the installer, and you should be ready to go.

## Installing an IDE
An IDE is an advanced text editor with tools on it to make programming easier.  These instructions will walk you through installing the Eclipse IDE on Windows.  Instructions for Mac and Linux computers should be similar.

__Important Note: As of right now, FRC plugins for a different IDE, Visual Studio Code (VsCode), are in beta.  It looks like they will be released in time for the 2019 season.  We will be migrating to VSCode as soon as possible, because ~~Eclipse sucks~~ VsCode is very easy and clean to use, and provides a nice intuitive versioning interface.  Downloading and familiarizing yourself with the VsCode interface wouldn't be a bad idea if you would like to get a head start.__

1. Download the Eclipse IDE from [the Eclipse Foundation's website](https://www.eclipse.org/), and run the intaller file.
2. When the installer opens, select the option to install _Eclipse IDE for Java Developers_ from the list.
3. Continue through the installation process, and open eclipse when you are finished.
    - If your installer fails, you can try a direct download [here](https://www.eclipse.org/downloads/packages/).
4. In the Eclipse top bar, select `Help > Install New Software`.
5. In the open dialog, click the `Add` button.
6. In the `Name:` Box, enter `FRC Plugins`.
7. Copy and paste `http://first.wpi.edu/FRC/roborio/release/eclipse/` into the `Location:` box, then click `Add`.
8. Check the box next to where it says `WPILib Robot Development`, then click `Next`.
9. Allow the installer to finish, and you should be ready to get started.

## Installing the FRC Update Suite (Windows Only)
__Note: The FRC Update Suite will need to be reinstalled when new versions are released in order to keep it up to date.__

The FRC Update Suite comes with a variety of tools that allow you to work on FRC Robots, most importantly the FRC Driver Station, which will allow you to control your robot from your laptop.  This set of software can only be installed on Windows.  If you don't install this (if, for example, you are using a Mac or Linux computer), you will still be able to program the robot, you will just not be able to control the robot, and will need to drive from a different computer.

1. Download the FRC software from [this link](http://www.ni.com/download/first-robotics-software-2015/5112/en/).  You will need to create an NI account.
    - __Side Note: I _think_ that that link is static, but I am unsure.  If you see that the year is wrong, you should look on the FRC website to find the proper one, and also update this wiki.__
2. Run the installer.  Install all components.  If it asks you for a serial number, or company name, or anything of that nature, you can simply leave those fields blank.

## Installing CTRE Software
Cross the Road Electronics (CTRE) makes some fantastic products, but these products require special software to use.  __Note: This only needs to be done if you plan to use any CTRE products (Talon SRX, Victor SP (Discontinued), Victor SPX, Pigeon IMU, or anything with a gadgeteer port on it).  This _does not_ apply to the PDP, VRM, or PCM, even those are all CTRE products.  Those can be used without any of the following installations.__

1. Download the latest CTRE Phoenix Framework Installer [here](http://www.ctr-electronics.com/installer-archive).
2. Unzip the downloaded folder, and run the installer that is inside.  It should guide you through installing the Phoenix framework on your computer, which contains all necessary CTRE utilities.  It is important to do this _after_ installing all other software components.

## Installing Internet Explorer 11
No, I am not kidding, you will actually need Internet Explorer 11 for FRC, since it still uses some outdated technologies.  Not Edge, not Chrome, not Firefox, nothing will work but Internet Explorer.  Instructions can be found [here](https://support.microsoft.com/en-us/help/17621/internet-explorer-downloads).  If you are running Windows 10, it should already be installed.