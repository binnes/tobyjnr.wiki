## Node-RED Setup

Node-RED is a graphical development environment which enables rapid application development.  Node-RED runs on Node.JS, so is available on the Raspberry Pi, it can run on local laptops or on the cloud.  Node-RED has an extensive library of 'nodes' available that add functionality, such as controlling hardware attached to the Raspberry Pi.  Before Node-RED can control TobyJnr some additional nodes and packages need to be installed.

`sudo apt-get install -y libasound2-dev`  
`curl https://get.pimoroni.com/unicornhat | bash`  
`cd ~/.node-red`  
`npm install node-red-contrib-speakerpi node-red-contrib-micropi node-red-node-pi-neopixel`  
`npm install node-red-node-watson node-red-dashboard node-red-contrib-camerapi`  
`npm install node-red-node-base64 node-red-node-weather-underground`  
`npm install node-red-node-pi-gpiod`  
`sudo nano /etc/rc.local`  
	/usr/bin/pigpiod -l  
`sudo reboot -n`  

