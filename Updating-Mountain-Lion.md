1. Shutdown the VM Image
1. Click on the CD icon &rarr; **Choose Disc or Disc Image...**
1. Choose the install CD image (e.g. 10_8_1.dmg); click **Open**
1. Click on the CD icon &rarr; **Connect CD/DVD** (if it says ***Disconnect CD/DVD***, hit **ESC**; the CD is already connected)
1. Get to the VM's EFI boot menu.  From the [VMware website](http://communities.vmware.com/message/1986698):
The whole process has to be performed quickly, as follows:
 * Power on the VM
 * Click in the VM window so that the mouse pointer vanishes.  This causes the VM to "grab" keyboard input.
 * Press and hold the Option key.
 * You need to have the Option key held down while the VMware splash screen is visible, so you do have to be reasonably quick.
1. Choose **Boot Manager**; press **return**
1. Choose **EFI VMware Virtual SCSI CDROM Drive (0.0)**; press **return**
1. You should be presented with the OS X Install Screen.

## Installing OS X

1. Select **Reinstall Mac OS X**; Click **Continue**.
1. Splash screen, click **Continue**.
1. Click **Agree**.
1. Click **Agree**, again.
1. Select the **NEWLY_IMAGED** (40GB) partition; click **Install** (takes ~7-30 minutes).
1. Select Country, e.g. ***United States***; click **Continue**.
1. Select keyboard layout, e.g. ***U.S.***; click **Continue**.
1. Select **Not Now**; click **Continue**
1. Click **Enable Location Services** if you want, click **Continue**
1. Enter Your Apple ID
 1. Type in your Apple ID, e.g. ***accounts+appstore@pivotallabs.com*** 
 1. Type in the password, e.g. ***Loves2dance***
 1. Click **Continue**
 1. Click **Agree**
 1. Click **Agree**
 1. Uncheck **Set up iCloud**; click **Continue**
1. Fill out the **Create Your Computer Account**
 1. Full Name: e.g. ***pivotal***
 1. Account Name:  e.g. ***pivotal***
 1. Password:  e.g. ***loves2dance***
 1. Verify:  e.g. ***loves2dance***
 1. Uncheck **Allow my Apple ID...**
 1. Password Hint: e.g. ***How do you feel about dancing?***
 1. Click **Continue**
 1. Confirm timezone; Click **Continue**
 1. Click **Skip** to Skip registration
 1. Click **Skip** again
 1. Click **Start Using your Mac**
 1. Bring up Finder; eject Mac OS X Install disk
 1. VMware &rarr; Virtual Machine &rarr; Install VMware Tools
 1. Click **Install**
 1. Click **OK** to continue anyway
 1. Double-click **Install VMware Tools**
 1. Click **Continue**
 1. Click **Continue**
 1. Click **Install**
 1. Type in your password; click **Install Software**
 1. Click **Continue Installation**
 1. Click **Restart**
 1. Complete installation & reboot
 1. Log in as user

1. Bring up a terminal
 1. Type **curl -LO https://github.com/downloads/kennethreitz/osx-gcc-installer/GCC-10.7-v2.pkg**
 1. Type **sudo installer -package *.pkg -target /**
 1. Type in your password
1. Click on the **App Store** icon in the dock.
 1. Type **Xcode** in the search bar; press **return**.
 1. Click on the gray **Free** button in Xcode.  It will turn into a green **Install App** button; click that.
 1. Enter your App Store userid & password (i.e. your Apple Id).
 1. Click on the Xcode Icon
 1. Click **Agree** to Xcode License Agreement
 1. Click **Install** to Xcode Component Installation
 1. Type in your password; click **Install Software**
1. Click **Start Using Xcode**
1. Click **Xcode** &rarr; **Preferences** &rarr; **Downloads** &rarr; **Components**
1. Select **Command Line Tools**; click **Install**
1. Enter your workstation password
1. Press **Cmd-Q** to quit Xcode.

1. System Preferences &rarr; Startup Disk &rarr; Persistent &rarr; Restart...


