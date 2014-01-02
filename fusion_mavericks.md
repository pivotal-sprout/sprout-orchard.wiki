# How do I set it up?
These instructions were tested under VMware Fusion 6.0.2, OS X Mavericks 9.0 and Xcode 5.

### Initial Virtual Machine Creation &amp; Disk Partitioning

Start VMWare Fusion

1. Make sure you've downloaded OS X Mavericks from the App Store.  Finder should show a folder */Applications/Install OS X Mavericks*
2. Click **Add &rarr; New...** (if you're not already prompted to choose a disc image)
1. Click **Install from disc or image**; Click **Continue**
1. Click **Use another disc or disc image...**
2. Browse to */Applications/Install OS X Mavericks*; Click **Open**; Click **Continue**
1. Click **Customize Settings**
	 * Select a save location for the VM, e.g. "/Volumes/image-factory/image-factory"
	 * Click **Save**
	 * Wait ~10 minutes
1. Click **Customize Settings**	 again
	 * Hard Disk: **100GB**
	 * Set Processors & Memory:<br />
	**2 processor cores**<br />
	**4GB**
	 * Network Adapter:<br />
	select **Bridged Networking &rarr; Ethernet** (you may decide to use WiFi if your connection is a wireless one)<br />
	**Advanced options &rarr; Mac Address:** click **Generate**
	 * *You'll probably want to create an entry for this machine in your DNS server and add the created MAC address to your DHCP server.*
1. Fire up the VM
1. Choose your language
1. **Disk Utility**
1. Partition into 2 partitions, one 70GB (name this partition **Persistent**), the other the remaining space (name this partition **NEWLY\_IMAGED**. You must use this exact string, there are many hardcoded dependencies in the scripts) [Partition Map Scheme: GUID Partition Table; Format: Mac OS Extended (Journaled)]
1. Click **Apply**; click **Partition**
1. **Disk Utility &rarr; Quit Disk utility** (don't use Cmd-Q to quit Disk Utility; you'll quit VMware Fusion instead)

### Install Mavericks on the Persistent partition

1. Click **Install OS X**; click **Continue**
1. Install OS X splash screen, click **Continue**.
1. Click **Agree**; Click **Agree** (yes, a second time)
1. Select the **Persistent** (70GB) partition; click **Install** (takes ~7-30 minutes).
1. Select Country, e.g. ***United States***; click **Continue**.
1. Select keyboard layout, e.g. ***U.S.***; click **Continue**.
1. Select **Don't transfer**; click **Continue**
1. Select **Don't sign in**; click **Continue**
1. Click **Skip**
1. Click **Agree**; click **Agree**
1. Fill out the **Create Your Computer Account**
 1. Full Name: e.g. ***pivotal***
 1. Account Name:  e.g. ***pivotal***
 1. Password:  e.g. ***loves2dance***
 1. (again)  e.g. ***loves2dance***
 1. Hint: e.g. ***How do you feel about dancing?***
 1. Modify other options as desired
 1. Click **Continue**
 1. Select **Don't register**; click **Continue**
 1. Click **Skip**
 1. Click **Start Using your Mac**
 1. **VMware &rarr; Virtual Machine &rarr; Update VMware Tools**
 1. Click **Install**
 1. If prompted *Do you want to use NEWLY_IMAGED to back up...*, click **Don't Use**
1. Double-click **Install VMware Tools**, go with defaults, click **Continue Installation** when prompted, 
 1. Click **Restart** to finish installing the software

### <a name="install_developer">Install Developer Tools</a>

1. Open **App Store**
2. Type **Xcode** in the searchbar
3. *Xcode* should be the first one; click the gray **FREE** button, click it.  It will turn into a green **INSTALL APP** button. Click it.
1. Enter your *Apple ID* and *Password*.  Click **Sign In**
1. Bring up Xcode
1. Click **Agree** (Xcode and iOS SDK License Agreement)
1. If you'll be doing IOS development, do the following:
	1. Click **Xcode** &rarr; **Preferences** &rarr; **Downloads** &rarr; **Components**
	1. Select most-recent IOS simulator; click **Install**; enter your password, click **Install Software**
1. **Xcode &rarr; Quit Xcode**
1. **App Store** &rarr; **Updates**
1. Install all available updates (i.e. click **UPDATE ALL**)
1. Click **Not Now** if it asks if you want to automatically install updates when they are ready
1. **App Store &rarr; Quit App Store**
2. (let it reboot if it needs to reboot)

### Set Up Second (NEWLY_IMAGED) Partition


1. *[We use our NetBoot server to boot an impartial drive to do the imaging; we need a more universal way; let me know if you find one that works for you]*
1. **VMware Fusion &rarr; Command + E &rarr; Startup Disk**; Choose **Network Adapter Ethernet**
2. Click **Restart...**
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
1. Click **Shut Down**
2. After it has shut down, **VMware Fusion &rarr; Command + E &rarr; Startup Disk**; Choose **Hard Disk**; Click **Restart...**
1. When it reboots, log in
1. *[With respect to our DeployStudio server, we have created a share, DeployStudio, which has our images in it.  We have also created a user *deploy*, with write permissions to that share.  You may choose to set up your environment differently]*
1. Mount the DeployStudio server's hard drive (in Finder: **Command + K &rarr; afp://deploystudio**; log in with a user with share permissions).  Check **Remember this password in my keychain**
1. Bring up **Terminal**
1. `DESTFILE=10.9.1-5.0.2-$(date -u +%Y-%m-%d-%H:%M).i386.hfs.dmg`
1. *(note: the following steps are perhaps overly cautious; shouldn't need to unmount/fsck/mount-read-only)*
1. `sudo diskutil unmount /Volumes/NEWLY_IMAGED`
1. `sudo fsck_hfs -r $(diskutil info NEWLY_IMAGED | grep Node | awk '{ print $3 }')`
1. `sudo diskutil mount readOnly $(diskutil info NEWLY_IMAGED | grep Node | awk '{ print $3 }')`
1. `sudo hdiutil create -srcfolder /Volumes/NEWLY_IMAGED /Volumes/DeployStudio/Masters/HFS/$DESTFILE`
1. `sudo asr imagescan --allowfragmentedcatalog --source /Volumes/DeployStudio/Masters/HFS/$DESTFILE`
1. `cd /Volumes/DeployStudio/Masters/HFS/; ln -sf $DESTFILE mav-beta\_mostly\_pristine.i386.hfs.dmg`

### Post-pristine Configuration of "Persistent" personality
1. Boot the OS X Build machine
1. System tweaks:
 * System Preferences &rarr; Energy Saver &rarr; **Computer Sleep** &rarr; Never
 * System Preferences &rarr; Energy Saver &rarr; **Display Sleep** &rarr; Never
 * System Preferences &rarr; Energy Saver &rarr; **Put the hard disk(s) ...** &rarr; Unchecked
 * System Preferences &rarr; Desktop & Screen Saver &rarr; Screen Saver &rarr; **Start after**: Never
 * System Preferences &rarr; Sharing &rarr; **Screen Sharing**: Checked
 * System Preferences &rarr; Sharing &rarr; **Remote Login**: Checked
 * System Preferences &rarr; Users & Groups &rarr; Login Options &rarr; Automatic login: ***pivotal***
 * System Preferences &rarr; Users & Groups &rarr; ***pivotal*** &rarr; Login Items &rarr; **+** (not the "+" under Login Options)<br />
Add the network share where the DeployStudio masters are located.
1. Fix sudo
  * Bring up a terminal
  * `sudo visudo`
  * append the following line to the sudoers:<br />
`%staff  ALL=(ALL) NOPASSWD: ALL`
  * `sudo mdutil -i off /`
1. Set up ssh *(note: if you have multiple Apple Orchard builds, e.g. one VM to build Mountain Lion, a different VM to build Mavericks, we suggest using the same set of ssh keys across the VMs)* <br/> To complete the next steps you need to have already set-up Jenkins, if that hasn't been done yet, please do that before proceeding.
 * `ssh-keygen -f ~/.ssh/id_sprout-orchard -N ''`
 * `cp ~/.ssh/{id_sprout-orchard.pub,authorized_keys}`
 * `scp ~/.ssh/id_sprout-orchard *jenkins_user@jenkins_server*:.ssh/`
 * [Pivotal Labs only: install ssh-keys to access private cookbooks]
1. Append id_sprout-orchard.pub to the end of the DeployStudio server's userid's .ssh/authorized_keys
1. Test passwordless ssh from the build VM to the DeployStudio:<br />
`ssh -i ~/.ssh/id_sprout-orchard deploy_userid@deploystudio_server`

## Setting up Jenkins

[Jenkins](http://jenkins-ci.org/) is an extendable open source continuous integration server.  This is how to set up Jenkins to kick off an automatic build of a new image every time a change is committed to the build cookbook(s).

1. Set up ssh's config
 * vim ~/.ssh/config<br />
Host *osx-build-machine*<br />
 IdentityFile ~/.ssh/id_sprout-orchard
 User *osx-build-machine-user*
 * test password-less ssh & sudo:  **ssh *osx-build-machine* sudo id**
1. Install Jenkins
1. Add the Git Plugin
1. Access Jenkins from its web interface

### Create the Jenkins job
For convenience, we have copied the [Jenkins XML configuration](https://github.com/pivotal-sprout/sprout-orchard/blob/master/assets/jenkins_sprout-orchard.xml) into the repo.

1. Job name: **Apple Orchard Mavericks Beta Image**<br />
free-style software project
1. Description: Creates images to be used by DeployStudio
1. Source Code Management
 1. Select **Git**
 1. URL of repository: **git://github.com/pivotal-sprout/sprout-orchard.git**		
1. Build Triggers
 1. Check **Poll SCM**
 1. Schedule 1,16,31,46 * * * *
1. Build
 1. Select **Execute Shell**
 1. Execute shell Command: Use [this](https://raw.github.com/pivotal-sprout/sprout-orchard/master/assets/jenkins.sh) shell script as a template, modifying the shell variables to suit your setup.
1. Click **Save**

### Create the Jenkins trigger job
1. Job name: **Apple Orchard Workstation Trigger**<br />
free-style software project
1. Click **OK**
1. Description: **Triggers a new build of Apple Orchard when the chef cookbook has been modified.**
1. Source Code Management
1. Select **Git**
 1. URL of repository: **https://github.com/pivotal-sprout/sprout-wrap.git**
1. Build Triggers
 1. Check **Poll SCM**<br />
 1. Schedule **&nbsp;1,16,31,46 * * * *&nbsp;**
1. Post-build actions
 1. Check **Build other projects**
 1. Projects to build **Apple Orchard ML Image**
1. Click **Save**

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

### Bonus Points:  Populate the cache directories
We found that caching downloaded software on the Jenkins server and pre-populating the build machine had a number of advantages, the greatest of which was reduced fragility (i.e. a build was more likely to complete because, for example, it wasn't dependent on being able to download source code from a server off the coast of Spain).  It also greatly speeded up the build process, and reduced Internet bandwidth usage.

#### On the build machine, after a successful build
sudo chown -R $USER /Volumes/NEWLY_IMAGED/var/chef/cache/

#### On the Jenkins machine, after a successful build
1. sudo mkdir -p /var/chef/cache
1. sudo chown -R *jenkins-user* /var/chef/cache
1. rsync -avH --delete --stats *osx-build-machine*:/Volumes/NEWLY_IMAGED/var/chef/cache /var/chef/
1. sudo mkdir -p /Library/Caches/Homebrew
1. sudo chown $USER /Library/Caches/Homebrew
1. rsync -avH --delete --stats *osx-build-machine*:/Volumes/NEWLY_IMAGED/Library/Caches/Homebrew /Library/Caches/