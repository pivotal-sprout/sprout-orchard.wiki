# Work in Progress

Don't use.

# How do I set it up?
These instructions were tested under VMware Fusion 7.1.1, OS X Mountain Lion 10.10.2

### Initial Virtual Machine Creation
1. Start VMWare Fusion
. **Cmd-N** to start a new virtual machine
1. Click **Continue without disc**
1. Use operating system or disc image (choose a disc or disc image); click **Continue**
1. Select the Yosemite install disk image (probably InstallESD.dmg); click **Continue**
1. Set Version to closest available match; click **Continue**
1. Click **Customize Settings**
 * Select a save location for the VM
 * Hard Disk: **110GB**
 * Set Processors & Memory:<br />
**2 processor cores**<br />
**4GB**
 * Network Adapter:<br />
select **Connect directly to the physical network (Bridged)**<br />
Advanced options &rarr; Mac Address: click **Generate**
 * *You'll probably want to create an entry for this machine in your DNS server and add the created MAC address to your DHCP server.*
1. Fire up the VM

### Disk Partitioning
1. You'll be presented with the *OS X* install screen
1. **Utilities &rarr; Disk Utility


1. Choose your language
1. Choose **Disk Utility**; click **Continue**
1. Partition into 2 partions, one 60GB, the other the remaining (Partition Map Scheme: GUID Partition Table; Format: Mac OS Extended (Journaled))
1. name the 70GB **Persistent**
1. name the other one **NEWLY\_IMAGED** (must use this exact string, currently lots of hardcoded dependencies in the scripts)
1. Click **Apply**; click **Partition**
1. **Disk Utility &rarr; Quit Disk utility** (don't use Cmd-Q to quit Disk Utility; you'll quit VMware Fusion instead)
 
### Install Yosemite on the Persistent partition
1. Select **Reinstall Mac OS X**; Click **Continue**.
1. Splash screen, click **Continue**.
1. Click **Agree**.
1. Click **Agree**, again.
1. Select the **Persistent** (70GB) partition; click **Install** (takes ~7-30 minutes).
1. Select Country, e.g. ***United States***; click **Continue**.
1. Select keyboard layout, e.g. ***U.S.***; click **Continue**.
1. Select **Not Now**; click **Continue**
1. Click **Enable Location Services** if you want, click **Continue**
1. Click **Skip**; click **Skip**
1. Click **Continue**; click **Agree**
1. Fill out the **Create Your Computer Account**
 1. Full Name: e.g. ***pivotal***
 1. Account Name:  e.g. ***pivotal***
 1. Password:  e.g. ***loves2dance***
 1. Verify:  e.g. ***loves2dance***
 1. Password Hint: e.g. ***How do you feel about dancing?***
 1. Click **Continue**
 1. Confirm timezone; Click **Continue**
 1. Click **Skip** to Skip registration; click **Skip** again
 1. Click **Start Using your Mac**
 1. Bring up Finder; eject Mac OS X Install disk
 1. VMware &rarr; Virtual Machine &rarr; Update VMware Tools
 1. Click **Install** to connect the Tools installer CD
 1. Click **OK** to continue anyway
 1. Double-click **Install VMware Tools**; go with defaults
 1. Click **Restart** to finish installing the software


### Set Up Second (NEWLY_IMAGED) Partition
1. Go to the Virtual Machine &rarr; CD/DVD(SCSI) &rarr; Connect CD/DVD. 
1. **System Preferences &rarr; Startup Disk &rarr**; Choose **Mac OS X Install ESD**
1. Click **Restart...**; click **Restart**
1. Bring up **Disk Utility**
1. Select **NEWLY_IMAGED**
1. Click **Restore**
1. Drag-and-drop **Persistent** to Source:
1. Drag-and-drop **NEWLY_IMAGED** to Destination:
1. Click **Restore**
1. Click **Erase**
1. **Disk Utility &rarr; Quit Disk Utility**
1. **Utilities &rarr; Terminal** to bring up terminal
1. Type **diskutil rename /Volumes/Persistent\ 1 NEWLY_IMAGED**
1. Click on the Apple in the upper-left-hand corner
1. Click **Startup Disk...** 
1. Select the **Persistent** partition
1. Click **Restart...**
1. When it reboots, log in
1. Bring up **Terminal**
1. Mount the DeployStudio server's hard drive.  Check **Remember this password in my keychain**
1. Type **DESTFILE=<i>10.10.2</i>-$(date -u +%Y-%m-%d-%H:%M).i386.hfs.dmg**
1. *(note: the following steps are perhaps overly cautious; shouldn't need to unmount/fsck/mount-read-only)*
1. Type **sudo diskutil unmount /Volumes/NEWLY_IMAGED**
1. Type **sudo fsck_hfs -r $(diskutil info NEWLY_IMAGED | grep Node | awk '{ print $3 }')**

1. Type **diskutil mount readOnly $(diskutil info NEWLY_IMAGED | grep Node | awk '{ print $3 }')**
1. Type **sudo hdiutil create -srcfolder /Volumes/NEWLY_IMAGED /Volumes/DeployStudio/Masters/HFS/$DESTFILE**
1. Type **sudo asr imagescan --allowfragmentedcatalog --source /Volumes/DeployStudio/Masters/HFS/$DESTFILE**
1. Type **cd /Volumes/DeployStudio/Masters/HFS/; ln -sf $DESTFILE ML\_mostly\_pristine.i386.hfs.dmg**


### Create the DeployStudio workflow

1. ssh into the DeployStudio server as the deploy user:  e.g. ***ssh deploy@deploystudio***
1. cd into the Masters directory, e.g. ***cd /Shared\ Items/DeployStudio/Masters/HFS/***
1. Create a symbolic link to the pristine image:  **ln -s ML_mostly_pristine.i386.hfs.dmg ML_HEAD.i386.hfs.dmg** 
1. Create *10.8 Recovery HD Creation.pkg* using [Der Flounder's](http://derflounder.wordpress.com/2012/06/26/creating-an-updated-recovery-hd/) recipe.
1. Put the resulting .pkg into DeployStudio's packages directory (e.g. */Shared Items/DeployStudio/Packages/* )
1. Open **DeployStudio Admin**
1. Enter the Server address, User name, and Password; click **Connect**
1. Select **Workflows** from the left hand navbar
1. Click the **+** button at the bottom (not the one that's grayed-out)
1. Enter the information:
 * Title, e.g. ***1 - ML HEAD***
 * Description, e.g. ***Mountain Lion (OS X 10.8) HEAD***
1. Click the **+** next to "Drop Tasks Here"
1. Drag-and-drop **Partition** over to the tasks
1. Configure the Partition:
 * Target Volume: **First Disk Available**
 * Checked: **Automate**
1. Drag-and-drop **Restore** over to the tasks, after "Partition"
1. Configure the Restore:
 * Target volume: **First disk available**
 * Image:  **HFS**, use the dropdown to select **ML_HEAD.i386.hfs.dmg**<br />
(you might need to restart the DeployStudio daemon to pick up the ML_HEAD dmg)
 * Checked: **Automate**
1. Drag-and-drop **Package Install** over to the tasks, after "Restore"
 * Target volume: **Previous task target**
 * Package: **10.8 Recovery HD Creation.pkg**
 * Checked: **Automate**
1. Drag-and-drop **Software update** over to the tasks, after "Package Install"
1. Click **Save**

