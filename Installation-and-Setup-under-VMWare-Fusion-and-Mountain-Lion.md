# How do I set it up?
These instructions were tested under OS X Mountain Lion 10.8 and Xcode 4.4

## Initial Virtual Machine Creation
1. Start VMWare Fusion
1. **Cmd-N** to start a new virtual machine
1. Continue without disc
1. Use operating system or disc image (choose a disc or disc image)
1. Select the ML install disk image (probably ESDInstall.dmg); click **Continue**
1. Set Version to closest available match; click **Continue**
1. Click Customize Settings
1. Select a save location for the VM
1. Set HDD to 70GB
1. Set CPU to 2 processor cores
1. Fire up the VM
1. Choose your language
1. Choose **Disk Utility**; click **Continue**
1. Use System Preferences to partition it into 2 partions, one 40GB, the other the remaining (Partition Map Scheme: GUID Partition Table; Format: Mac OS Extended (Journaled))
1. name the 40GB one after the hostname (e.g. "***osx-build-machine***")
1. name the other one "**NEWLY_IMAGED**" (must use this exact string, currently lots of hardcoded dependencies in the scripts)
1. Click **Apply**; click **Partition**
1. **Cmd-Q** to quit Disk Utility.
 
### Install Lion on the Persistent partition
1. Select **Reinstall Mac OS X**; Click **Continue**.
1. Splash screen, click **Continue**.
1. Click **Agree**.
1. Click **Agree**, again.
1. Select the **Persistent** (40GB) partition; click **Install** (takes ~7-30 minutes).
1. Select Country, e.g. ***United States***; click **Continue**.
1. Select keyboard layout, e.g. ***U.S.***; click **Continue**.
1. Select **Not Now**; click **Continue**
1. Enable location services if you want
1. Enter Your Apple ID
 1. Type in your Apple ID, e.g. ***accounts+appstore@pivotallabs.com*** 
 1. Type in the password, e.g. ***Loves2dance***
 1. Click **Continue**
 1. Click **Agree**
 1. Click **Agree**
 1. Uncheck iCloud; click **Continue**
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
 1. VMware &rarr; Virtual Machine &rarr; Install VMware Tools
 1. Complete installation & reboot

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
1. Press **Cmd-Q** to quit Xcode.
 
1. In your terminal window
 1. Type **sudo xcode-select -switch /Applications/Xcode.app/Contents/Developer**
 1. Type **sudo softwareupdate -i -a**

1. Bring up **Address Book**; remove the entry corresponding to the Appstore user (to avoid Chrome using that information to pre-populate address fields) (we want to minimize the personally-identifiable information)

### Create the mostly-pristine image on the DeployStudio server:
1. Click **Apple Icon** &rarr; **Restart**; click **Restart**
1. Hold down the **Option** key while rebooting.
1. Select the DeployStudio Netboot.  You have set up a DeployStudio NetBoot server, haven't you?
1. Click **Create a master from a volume**
1. Press the **Play** button (looks like an arrow).
1. On the Hard Drive dropdown, select **NEWLY_IMAGED**
1. Image name, e.g. ***10.7.4_4.3.3_12.07.06_23.21***
1. Press the **Play** button (looks like an arrow).
1. When it's finished, you'll need to create a symbolic link on the DeployStudio server, in the Masters/HFS subdirectory, e.g.<br />**ln -s 10.7.4\_4.3.3\_12.02.23\_23.30.i386.hfs.dmg lion\_mostly\_pristine.i386.hfs.dmg**
1. The machine will reboot when it has finished.
1. Click **Restart** on the login screen.
1. Hold down the **Option** key while it reboots.
1. Select **Persistent**. Click the **&uarr;**.


#### **Only if you use VMWare Fusion**.  
VMWare Fusion does not allow netbooting (as of 4.1.3).  If that is the case, you can still create the mostly-pristine image on the DeployStudio server, but the process is more complex:

1. Boot from the Install image, again.
1. Bring up **Disk Utility**
1. Select **NEWLY_IMAGED**
1. Click **Restore**
1. Drag-and-drop **Persistent** to Source:
1. Drag-and-drop **NEWLY_IMAGED** to Destination:
1. Click **Restore**
1. Click **Erase**
1. Click on the Apple in the upper-left-hand corner
1. Click **Startup Disk...** 
1. Select the first **Persistent** partition
1. Click **Restart...**
1. When it reboots, log in
1. Bring up **Terminal**
1. Type **sudo diskutil rename /Volumes/Persistent\ 1 NEWLY_IMAGED**
1. Mount the DeployStudio server's hard drive.  
1. Type **DESTFILE=*10.7.4-4.3.3*-$(date +%y.%m.%d-%H.%M).hfs.dmg**
1. Type **sudo hdiutil create -srcfolder /Volumes/NEWLY_IMAGED /Volumes/DeployStudio/Masters/HFS/$DESTFILE**
1. Type **sudo asr imagescan --allowfragmentedcatalog --source /Volumes/DeployStudio/Masters/HFS/$DESTFILE**
1. Type **cd /Volumes/DeployStudio/Masters/HFS/; ln -sf $DESTFILE lion\_mostly\_pristine.i386.hfs.dmg**

### Post-pristine Configuration of "Persistent" personality
1. Boot the OS X Build machine
1. System tweaks:
 * System Preferences &rarr; Energy Saver &rarr; **Computer Sleep** &rarr; Never
 * System Preferences &rarr; Energy Saver &rarr; **Display Sleep** &rarr; Never
 * System Preferences &rarr; Energy Saver &rarr; **Put the hard disk(s) ...** &rarr; Unchecked
 * System Preferences &rarr; Desktop & Screen Saver &rarr; Screen Saver &rarr; **Start Screen Saver**: Never
 * System Preferences &rarr; **Screen Sharing**: Checked
 * System Preferences &rarr; **Remote Login**: Checked
 * System Preferences &rarr; Users & Groups &rarr; Automatic login: ***pivotal***
 * System Preferences &rarr; Users & Groups &rarr; ***pivotal*** &rarr; Login Items &rarr; **+**<br />
Add the network share where the DeploySutdio masters are located.
1. Fix sudo
 * Bring up a terminal
 * sudo visudo
 * append the following line to the sudoers:<br />
%staff  ALL=(ALL) NOPASSWD: ALL
1. Set up ssh
 * ssh-keygen -f ~/.ssh/id_apple_orchard -N ''
 * cp ~/.ssh/{id_apple_orchard.pub,authorized_keys}
 * scp ~/.ssh/id_apple_orchard *jenkins_user@jenkins_server*:.ssh/
 * [Pivotal Labs only: install ssh-keys to access private cookbooks]
1. Append id_apple_orchard.pub to the end of the DeployStudio server's userid's .ssh/authorized_keys
1. Test:<br />
ssh -i ~/.ssh/id_apple_orchard *deploy_userid@deploystudio_server*

## Setting up Jenkins

[Jenkins](http://jenkins-ci.org/) is an extendable open source continuous integration server.  This is how to set up Jenkins to kick off an automatic build of a new image every time a change is committed to the build cookbook(s).

1. Set up ssh's config
 * vim ~/.ssh/config<br />
Host *osx-build-machine*<br />
 IdentityFile ~/.ssh/id_apple_orchard
 * test:  ssh *osx-build-machine*
1. Install Jenkins
1. Add the Git Plugin
1. Access Jenkins from its web interface

### Create the Jenkins job
1. Job name: **Apple Orchard Image**<br />
free-style software project
1. Description: Creates images to be used by DeployStudio
1. Source Code Management
 1. Select **Git**
 1. URL of repository: **git://github.com/pivotalexperimental/apple_orchard.git**		
1. Build Triggers
 1. Check **Poll SCM**
 1. Schedule * * * * *
1. Build
 1. Select **Execute Shell**
 1. Execute shell Command: Use [this](/pivotalexperimental/apple_orchard/master/assets/jenkins.sh) shell script as a template, modifying the shell variables to suit your setup.

### Create the Jenkins trigger project
1. Project name: **Apple Orchard Trigger**
1. Source Code Management
1. Select **Git**
 1. URL of repository: **git@github.com:pivotal/pivotal_workstation.git**
1. Build Triggers
 1. Check **Poll SCM**<br />
 1. Schedule 1,16,31,46 * * * *
1. Build
 1. Execute Shell

### Bonus Points:  Populate the cache directories
We found that caching downloaded software on the Jenkins server and pre-populating the build machine had a number of advantages, the greatest of which was reduced fragility (i.e. a build was more likely to complete because, for example, it wasn't dependent on being able to download source code from a server off the coast of Spain).  It also greatly speeded up the build process, and reduced Internet bandwidth usage.

#### On the build machine, after a successful build
sudo chown -R $USER /Volumes/NEWLY_IMAGED/var/chef/cache/

#### On the Jenkins machine, after a successful build
1. sudo mkdir -p /var/chef/cache
1. sudo chown -R user /var/chef/cache
1. rsync -avH --delete --stats *osx-build-machine*:/Volumes/NEWLY_IMAGED/var/chef/cache /var/chef/
1. sudo mkdir -p /Library/Caches/Homebrew
1. sudo chown $USER /Library/Caches/Homebrew
1. rsync -avH --delete --stats *osx-build-machine*:/Volumes/NEWLY_IMAGED/Library/Caches/Homebrew /Library/Caches/