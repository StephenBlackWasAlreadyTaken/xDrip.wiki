__Please note: this is NOT created by or supported by Dexcom__


## What is it?

If you have a Dexcom Share receiver and an android device, this will allow you to retrieve data from the receiver wirelessly (Through the magic of Bluetooth Low Energy)


## Things to Note:
* While your collection service is set to DexcomShare, you will not be able to calibrate in app, all calibrations must take place on the dexcom reciever.
* You will not be using the xDrip algorithm, You will be using Dexcoms own algorithm and calculated values!
* Turning on predictions wont do anything, they are disabled since you are using Dexcoms calculations.
* This DOES fetch raw data and calibrations and send them to NightScout
* Uploading to Dexcoms servers from this app has been temporarily disabled until I get a chance to talk with them.
* This integrates with NightWatch! Yay! That means you can have your Dexcom Share numbers on your watch!!
* This also (might) work with the camping mode watchface from NightScout. (I dont have a pebble to test it, please let me know if it does not work or if there are errors on the pebble)

## KitKat vs Lollipop!
The bluetooth implementation on kitkat has many bugs. These bugs mean that if your device becomes disconnected from the Dexcom Reciever (this would happen if you go out of range from it or reboot the phone or turn bluetooth off or anything like that) then there is no way for the two devices to connect back together on their own again, You will have to tell each device to forget each other before they can connect again.

To tell xDrip to forget the share, open the xDrip menu and choose system status. In there choose forget device.
Next, on the Dexcom, go into the menu -> Settings -> Share -> Forget Device, then choose to turn shares bluetooth back on.
Now, in xDrip, choose scan for bt and select the Dexcom again. You should be back up and running in about a minute!!

If your device has the option to update to Lollipop, I highly recommend it!! Then you wont need to deal with the issue explained above.
One thing to note about lollipop, since its so good at connecting and disconnecting, it actually disconnects between each reading, so if you are worried by seeing not connected on the system status page, dont worry, it should only try to connect about once every 5 minutes!


## How to Set up the app:
* Install it!
  * If you get an error installing it that says it couldnt parse the package, your device does not support bluetooth low energy or is on too old of a version of android, try and update it!
  * If you get an error that you cant install from unknown sources, go into your phones settings -> security -> unknown sources and turn that on!

* Configure it!
  * Open the app and go to settings
  * Set Dexcom Data Collection Method to DexcomShare
  * Scroll down a bit more and then enter your 10 character Dexcom Receiver serial number (its on the back of the receiver and should start with 2 letters)
  * go back into the main screen of the app, then in the menu choose scan for bt
  * Tap scan on the top right hand corner
  * Select DEXCOMRX, That will bring you back to the main screen
  * You should see a message telling you to start your sensor, it means to start your sensor in this app
  * Go into the menu again and choose start sensor, then enter the approximate time and date the sensor started

Thats it, just wait a bit, if after about 5 minutes you dont have any data on your graph, follow the steps I described above for disconnecting in the KitKat vs Lollipop section!

## Whats new in this version???
* Filtered data now sending in expected format
* Fix a crash that happened when unpairing from the phone settings rather than the app
* Fix a crash that could happen if the share disconnects mid reading

# Download Here:
###  __Beta 3 (3/24/15)__  -  [xDrip with Share2 Support, Beta3](http://bit.ly/1HBTRBt)