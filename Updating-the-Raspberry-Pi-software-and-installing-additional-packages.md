Once the Pi has been setup and is on the network you need to ensure all the pre-installed software is up to date.  There are also some additional packages that need to be installed.  

## Updating the installed software

To update the installed software you need command line access to the Raspberry Pi.  This can be using a terminal on the desktop or a remote ssh session.  You then need to enter the following commands:  
 
`sudo apt-get update`  
`sudo apt-get upgrade -y`  
`sudo apt-get autoremove -y`
`update-nodejs-and-nodered`  
`sudo systemctl enable nodered.service`    
`sudo reboot`  

