## Background
Sound can be a little challenging on the Raspberry Pi when also connecting certain hardware.  The Raspberry Pi has no dedicated sound hardware, but uses the 2 available PWM (Pulse Width Modulation) channels to generate an audio signal for the 3.5mm audio output socket.  However, if one of the PWM channels is needed to drive other attached hardware, then there is a conflict and the audio output will usually no longer work.  

TobyJnr needs a PWM channel to drive the RGB LED (see [here](GPIO)), so cannot provide audio via the 3.5mm audio output socket.  

There are 2 options for sound with TobyJnr:   
* [Bluetooth audio](Getting-Sound-to-work-on-the-Raspberry-Pi#bluetooth-audio-output)  
* [USB connected sound card](Getting-Sound-to-work-on-the-Raspberry-Pi#usb-audio-output)  
**Note:** some speakers use  a USB connection for sound, but still require the audio signal via the 3.5mm audio output - these speakers will not work.  The USB connected audio hardware you choose needs to support the audio signal via the USB cable.  

These instructions assume you are using a USB microphone connected to TobyJnr.  

### Bluetooth Audio Output  
**Note:** The Bluetooth audio software and configuration in Raspbian changed when Raspbian Stretch was released, so the instructions here will not work with earlier versions of Raspbian, such as Raspbian Jessie.  

There are many Bluetooth speakers on the market that use a Bluetooth connection for the audio signal.  The easiest way to connect a Bluetooth speaker is to use the Raspberry Pi Graphical User Interface (GUI) to pair the speaker then configure the sound to use the speaker (I usually use a VNC connection to access the GUI).  

Turn on your speaker and make sure it is discoverable and not connected to any other device you have.  Then click the Bluetooth icon in the top toolbar of the Raspberry Pi graphical user interface (I connect via VNC).
[[images/bt_addDevice.png|Add Device]]  
Select to Add Device... then select the speaker from the list of found devices then press pair.  [[images/bt_pairDevice.png|Pair Device]]  

After a short while your speaker should be paired with the Raspberry Pi.  You now need to select the speaker as the output device.  Right click the speaker icon in the top toolbar and you should see your Bluetooth speaker as an option.  Select the Bluetooth speaker.  
[[images/audio_SelectBTdevice.png|Select speaker]] 
 
The speaker should then be connected and you should hear any connection tone your speaker makes.  The speaker is now connected to your Raspberry Pi and is the default output sound device.  You should now be able to play audio from the browser, select a favourite radio station or YouTube clip to test audio output is working.  

**Note:** When you power on your TobyJnr you should make sure that the speaker is powered on an is waiting for a connection before powering on TobyJnr, as this should ensure that speaker automatically connects and will be the default audio out device so you won't need to manually connect to the speaker.

Now the audio out is working just a few settings to check for the audio input, using the USB microphone.  Right-click the speaker icon in the top toolbar and select USB Device Settings...  
[[images/audio_USBSettings.png|USB Device Settings]]

Press the Select Controls... button and ensure that the Microphone and Auto Gain Control are both selected.   [[images/audio_controls.png|Select controls]]  

Then in the Capture setting ensure the Microphone is enabled and the volume control is set to high.  [[images/audio_micControl.png|Mic control]]  

Then move to the Switches tab and ensure that Auto Gain Control is selected  
[[images/audio_MicGain.png|Gain control]]  
Then select OK to close the settings dialog.  You should now have audio working.  


### USB Audio Output  
Configuring USB audio is a little more tricky than Bluetooth.  