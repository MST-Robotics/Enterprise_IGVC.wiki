You might as well run the graphical installer first thing:

    cd ${HOME}/NVIDIA-INSTALLER
    sudo ./installer.sh

Then reboot the board.

Now, you need to set up the Jetson board. I highly recommend using the Grinch kernel from this guide:

https://devtalk.nvidia.com/default/topic/795734/embedded-systems/-customkernel-the-grinch-21-2-1-for-jetson-tk1/

The stock Nvidia kernel doesn't include support for as many devices as the Grinch Kernel does. The host computer setup is to be performed on an Ubuntu computer with the Jetson board connected in force recovery mode. If you would like to have more space on the internal EMMC (the default is about 8GB), then instead of doing the 
sudo ./flash.sh jetson-tk1 mmcblk0p1 step, instead do 

    sudo ./flash.sh -S 14580MiB jetson-tk1 mmcblk0p1

That gives you 14.58 GB of usable space on the Jetson board. Continue to follow the guide above.

Once your Jetson board is flashed, reboot it, connect it to a monitor, and login. It might login automatically.

Then, before you do anything else, do this step:

    sudo apt-mark hold xserver-xorg-core

This prevents any overwrites to the Nvidia Graphics Driver. Then, add the universe repository:

    sudo apt-add-repository universe
    sudo apt-get update

This will be pretty useful in the future:

    sudo apt-get install bash-completion command-not-found

If you don't want any of those pesky ads, then do this:

    gsettings set com.canonical.Unity.Lenses disabled-scopes "['more_suggestions-amazon.scope', \
        'more_suggestions-u1ms.scope', 'more_suggestions-populartracks.scope', 'music-musicstore.scope', \
        'more_suggestions-ebay.scope', 'more_suggestions-ubuntushop.scope', 'more_suggestions-skimlinks.scope']"

Follow this guide to install CUDA and OpenCV. It also shows you how to boost your Jetson's performance.

http://myzharbot.robot-home.it/blog/software/configuration-nvidia-jetson-tk1/

Remember, you don't have to do all of the tweaks from the link above. You don't have to set up remote desktop or set up your Jetson board as a wifi access point if you don't want to. Following the CPU performance part might help though. Also, when installing ROS, as he said, only install ros-indigo-ros-base.

After installing CUDA, OpenCV and ROS, if you have code that uses OpenCV and ROS, you almost definitely run into a problem with the two. To fix this, follow _L0g1x_'s guide here:

http://l0g1x.pl/?p=39

To just sum up what the above link will say, download his debian file (from link below) and install it via:

    sudo dpkg -i ros-indigo-cv-bridge-tegra_1.11.6-l0g1x-2.deb

https://www.dropbox.com/s/2i2pu3zjm4e9zu5/ros-indigo-cv-bridge-tegra_1.11.6-l0g1x-2.deb?dl=0
^^^^^^^^^^(Here is the link to his debian file, or you can just get it from here too http://l0g1x.pl/?p=39)

**Remote Desktop:**
To setup remote desktop follow the instructions here: https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-14-04.

To connect to the jetson afterwards copy this script and run it.  Make sure to chmod +x to allow it to run as an executable

    #!/bin/sh
    ssh -C -f -L 5901:localhost:5901 ubuntu@jetson \
        x11vnc -safer -localhost -nopw -once -display :1 \
        && sleep 5 \
        && vncviewer localhost:1

The jetson uses a package called robot_upstart to create a service that runs the code automatically on startup.  Documentation for this package can be found at [https://wiki.ros.org/robot_upstart](https://wiki.ros.org/robot_upstart).