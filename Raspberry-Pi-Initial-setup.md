The Raspberry Pi initial setup requires you to create populate the micro SD card with the raspbian operating system and then on the first boot you need to configure the Raspberry Pi networking to meet your requirements.  There are many different paths to get to the required end result depending on how you want to initially access the Pi and your local network environment.  

## Flashing the SD Card
There are 2 options for flashing the SD card.  
### NOOBS
One is using a boot environment called NOOBs (New Out Of the Box Software), which walks you through the options to setup the micro SD card.  However, using NOOBS requires you to be working directly on the Pi, with it connected to a TV or monitor with an HDMI cable and have a USB keyboard and mouse attached.  The process is described [here](https://www.raspberrypi.org/learning/software-guide/quickstart/).  You should select to install Raspbian when offered the list of available operating systems.  Once Raspbian boots you are ready to configure the networking and then performing the necessary updates, described below.

### Raspbian
The other option is to directly flash Raspbian onto the micro-SD card, using a flashing application such as [Etcher](https://etcher.io).  Instructions for installing Raspbian to the micro-SD card can be found [here](https://www.raspberrypi.org/documentation/installation/installing-images/README.md).  Installing Raspbian to the micro-SD card can enable you to access the Raspberry Pi without needing a monitor, keyboard and mouse to be attached to the Pi.  Details can be found in [this video](https://developer.ibm.com/tv/setting-up-your-raspberry-pi-without-a-keyboard-mouse-or-monitor/).  

I find that a direct Ethernet cable connection between my laptop and the Raspberry Pi is the most reliable option.  _Note, Microsoft Windows users will need to install [additional software](https://support.apple.com/kb/dl999?locale=en_GB) to enable local name resolution between Windows and Raspbian.  A terminal application is also needed on Windows, such as [putty](http://www.putty.org)._    

The setup process requires you to be able to access the graphical user interface of the Raspberry Pi, so if you are not using an HDMI connected TV or monitor, then you should install a VNC application on your laptop to remotely access the graphical user interface of the Raspberry Pi.  Details of VNC access can be found [here](https://www.raspberrypi.org/documentation/remote-access/vnc/README.md).   

### First boot and system setup
When you first boot your pi you need to do some initial configuration.  To do this you need to access a command line.  If working directly on the Pi with keyboard, mouse and monitor there is a GUI version of the configuration application available from the menu:  
[[images/gui_sc_1.png|Raspberry Pi Configuration]]  
If accessing remotely you need to establish a connection to the pi using ssh.  On Windows you can use an application, such as putty.  On Linux and MacOS you can use the terminal application and the ssh command.  You need to connect using the following details:  
* Host : raspberrypi.local  
* Name : pi  
* Password : raspberry   
so in a terminal window on linux or MacOS the command is:  
`ssh pi@raspberrypi.local`  
you should then be promoted for the password, which is raspberry.

When you have command line access to your pi you need to enter the command:  
`sudo raspi-config`  
then you should see the config utility:  
[[images/cl_sc_1.png|Raspberry Pi Software Configuration Tool]]  
