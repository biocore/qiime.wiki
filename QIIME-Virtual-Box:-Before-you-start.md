```
   ___      _____  _____  ____    ____  ________
 .'   `.   |_   _||_   _||_   \  /   _||_   __  |
/  .-.  \    | |    | |    |   \/   |    | |_ \_|
| |   | |    | |    | |    | |\  /| |    |  _| _
\  `-'  \_  _| |_  _| |_  _| |_\/_| |_  _| |__/ |
 `.___.\__||_____||_____||_____||_____||________|
```

QIIME 1.9.0 Virtual Box (Ubuntu 12.04 64-bit)
www.qiime.org

Getting help: help.qiime.org
QIIME script index: scripts.qiime.org
QIIME workshops: workshops.qiime.org
QIIME help videos: videos.qiime.org
StarCluster (building AWS-based clusters): star.mit.edu/cluster
IPython, and the IPython Notebook: ipython.org
Software Carpentry (educational resources for Linux and scientific computing):
    software-carpentry.org

QIIME is powered by scikit-bio: scikit-bio.org
Qiita, QIIME-powered microbiome data storage and analysis: qiita.microbio.me
biocore, collaboratively developed bioinformatics software: github.com/biocore

To print configuration and version info for QIIME and its dependencies, run:
```
    print_qiime_config.py
```

# Copy/paste in the Virtual Box

To copy and paste to and from all applications except the terminal, use control-c and control-v, respectively. To copy and paste to and from the terminal, use control-shift-c and control-shift-v, respectively. Note however that you will need to install the guest additions BEFORE this works. The steps for installing the guest additions are described in this document. You can also copy and paste via the 'Edit' menu before or after installing the guest additions.

# Installing Guest Additions
Before getting started with QIIME, you should install the VirtualBox guest additions. The guest additions are a set of applications that will be installed in the virtual machine to add convenient functionality, including enabling a larger display window.

To install the guest additions:

1. Release the mouse pointer from this window using either the left Command-key (Mac) or the right Control-key (Windows).

2. Go to the VirtualBox menu and select Devices->Install Guest Additions... Click back into the Virtual Box, and then click 'Places' on the menu bar. Select VBOXADDITIONS_4.0.2_69518. (Note the name VBOXADDITIONS_4.0.2_69518 may differ depending on your version of VirtualBox.) A new window should appear in the virtual machine. Hit Open Autorun Prompt.

3. Open a terminal by clicking on the black window with a > in the side menu bar of the virtual machine, and paste this command into the terminal:
   ```
   sudo /media/VBOXADDITIONS_4.0.2_69518/VBoxLinuxAdditions.run
   ```
   Again, the directory name VBOXADDITIONS_4.0.2_69518 may differ depending on your version of VirtualBox. You can run 'ls /media' to find the name of this directory. When prompted, enter the password: qiime

4. When that command is finished running (i.e., you get a command prompt back), restart the virtual machine by clicking the power button to the right of the words 'Qiime User' in the upper right corner of the virtual machine window and then selecting 'Shut Down...'. Click 'Restart' when prompted.

   After the Virtual Box restarts, you're ready to start using QIIME! Please visit www.qiime.org for documentation, tutorials, and other resources. For getting help with QIIME, please visit help.qiime.org.

# Fixing internet access in the Virtual Box
If your virtual machine does not have Internet access, follow these steps:

1. Open a terminal and run the following command:
  ```
  sudo lshw -c network
  ```
  This should show you the network card(s) available to your virtual machine. Look for their "logical name" and write them down.

2. Run the following command to open a file for editing:
  ```
  sudo gedit /etc/network/interfaces
  ```

3. For each network card available, add entries to this file that look like:
  ```
  auto <logical_name>
  iface <logical_name> inet dhcp
  ```
  For each entry, be sure to replace <logical_name> with the logical name of the network card from step 1.

4. Run the following command:
  ```
  sudo /etc/init.d/networking restart
  ```
You may need to restart the virtual machine again. You will only need to do this once.

# Transferring files to and from the Virtual Box

**IMPORTANT**: You need to install the guest additions BEFORE this will work (see the instructions above).

To analyze your data with the QIIME Virtual Box you will need to have access to your files inside of this virtual machine. There are several ways to accomplish this, including:

1. E-mail the data to yourself, if size permits, and check your email using a web browser (e.g., Firefox or Google Chrome) within the virtual box.

2. Create a shared folder between your real machine (the host) and the virtual machine (the guest):

  - At the bottom of the virtual machine screen there are some icons.
    On Mac OS X: Click once on the blue/grey folder.
    On Windows: Right-click on the blue/grey folder.
  - Select "Shared Folders Settings..."
  - A new window will open. Select the blue/grey folder icon with a green plus sign on the right of the new screen.
  - A new window will open. On the "Folder Path" option select the down arrow and click on the "Other..." option.
  - A new window will open. Select the folder that you want to share with your virtual machine. Click OK.
  - Change the "Folder Name" option to Shared_Folder, select the "Make Permanent" option and make sure that the "Read-only" option is not selected. Click OK.
  - Click OK.
  - Open a terminal on your virtual machine and run the following command:

    sudo mount -a

   If you do this every time you restart your machine you will have the connection to your real machine through the Shared_Folder on your virtual machine desktop.

3. Post the data on an external server and retrieve it using wget, scp, sftp, etc.