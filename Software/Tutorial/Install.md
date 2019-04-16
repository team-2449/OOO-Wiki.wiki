# Installing Software
In order to complete these tutorials, you need a computer and a few pieces of software.  The purpose of each of these pieces will be explained in the next tutorial as you begin to use them.  I wrote these tutorials for the Windows 10, since that is what most of you will be using.  If you are using another platform, let me know so I can update the tutorials.

## Installing Java
You still need to do this if you think that you have java installed on your machine.  There are tons and tons of different versions of Java, and the one that you probably have on your computer will only allow you to run software, not develop it.  The new version that you are about to install will not mess up the old one, or any software that relies on it.

1. Go to [Oracle's Website](https://www.oracle.com/technetwork/java/javase/downloads/index.html) and Download the latest JDK installer.
2. Run the installer file that you just downloaded, and complete the install

## Configuring your Java PATH
This step might be a bit confusing, and can be a bit challenging.  What you are doing is telling your computer exactly where the Java stuff you just installed is located.  Normally when you install software, it will do this automatically, but Java leaves it up to the developer to tell the computer where their "main" version is located in case they choose to install more than one version.  We want your main version to be the one you just installed.  I am not on windows, so I copied these instructions.  Let me know if they don't work.

1. Launch "Control Panel" ⇒ (Optional) "System and Security" ⇒ "System" ⇒ Click "Advanced system settings" on the left pane.
2. Switch to "Advanced" tab ⇒ Click "Environment Variables" button.
3. Under "System Variables" (the bottom pane), scroll down to select variable "Path" ⇒ Click "Edit...".
4. You shall see a TABLE listing all the existing PATH entries (if not, goto next step). Click "New" ⇒ Click "Browse" and navigate to your JDK's "bin" directory, i.e., "c:\Program Files\Java\jdk-12.0.{x}\bin", where {x} is your installation update number ⇒ Select "Move Up" to move this entry all the way to the TOP.
5. Log out and log back in to apply changes

## Install Visual Studio Code
If you already have Visual Studio Code, you can skip this.  If you have Eclipse, I highly recommend switching to VSCode, not just because it is now the FRC Standard, but I also recommend it personally, and use it for almost all of my work.  If you have no idea what I am talking about, follow these instructions.

1. Go to the [VSCode Website](https://code.visualstudio.com/).
2. Download and install the proper version.

## Install the VSCode Java Extension
VSCode runs almost entirely off of plugins.  This one will give it Java Support.

1. Open VSCode
2. Press Ctrl+Shift+P
3. Start to type "Install Extensions" in the box that shows up, and select the correct option.
4. In the Extensions bar that shows up, search for the Java Extension Pack, which is published by Microsoft, and select it.
5. Press "Install".
6. Once all of the extensions in the pack finish installing, restart VSCode to enable them.


That is all of the software setup for this tutorial.  Continue on to the [First Program Tutorial](FirstProgram).