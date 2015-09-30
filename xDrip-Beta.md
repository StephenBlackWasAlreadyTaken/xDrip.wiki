
### [Beta4 v2.0.3 (click here to download)](https://drive.google.com/file/d/0B9-XAGxWboTmYTBvNVV0V2JwbUU/view?usp=sharing)
Additions:
 * Mongo3 support for reals this time
 * BGs read aloud ([@AdrianLxM](https://github.com/AdrianLxM))
 * Sensor location data collection (for algorithm improvements) ([@tzachi-dar](https://github.com/tzachi-dar))
 * Various minor bugfixes

### [Beta3 v2.0.2 (click here to download)](http://bit.ly/1Nmj5qq)
Additions:
 * Fixed Dexcom Share server uploading
 * Added Dexcom Share Follower management (under settings > Dexcom Share Server Upload > Manage followers)
 * Added transmitter battery level to the System Status page (relevant for wixel users) ([@AdrianLxM](https://github.com/AdrianLxM))
 * Updated Mongo Library to support new Mongo DB versions ([@AdrianLxM](https://github.com/AdrianLxM))
 * Added calibration entries to graph ([@JacoCronje](https://github.com/JacoCronje))
 * Fixed an issue where sensors over 25 days old displayed as negatives ([@JacoCronje](https://github.com/JacoCronje))

### [Beta2 v2.0.1 (click here to download)](http://bit.ly/1IseUTg)
Additions:
 * Added an errors screen where users can view recently thrown errors for troubleshooting (found in settings)
 * Vibrate on notifications can now be toggled on and off
 * Support for Pebble Time

BugFixes:
 * Fixed a crash that happened when run in foreground was enabled but there was no data to display
 * Fixed a crash that happened when a lollipop user had bluetooth turned off and hit scan bt devices
 * Fixed a crash that happened if you opened and closed the app super fast!
 * Updated the graphing library to hopefully fix a rare crash
 * Fixed an error where changing a collection service did not take place right away
 * Attempted to fix an error that may have been preventing certain secrets from working on the new nightscout.net
 * Fixed an issue where hitting an option in the drawer would sometimes open the wrong window
 * Unified deltas across the app

**PEBBLE USERS** 

Please note that if you want to use the offline watchface after updating to this app you will need to uninstall the watchface and then grab the newest version of the xDrip watchface from the pebble store. 
>  the xDrip watch face no longer includes vibrations for BGL alerts. These are now all done in the xDrip BGL alerts code, and sent to the watch as notifications.
This means that you must enable Third Party App Notifications in the Pebble or Pebble Time app Notifications settings on the phone, and ensure either All Apps, or xDrip is selected to send notifications.

You can grab the latest watchface here: [https://apps.getpebble.com/applications/55b97282a06a0eb253000094](https://apps.getpebble.com/applications/55b97282a06a0eb253000094)
### [Beta v2.0.0 (click here to download)](http://bit.ly/xDrip-2-0-Beta)

Changes:
 * Alarms and Alerts overhaul ([@tzachi-dar](https://github.com/tzachi-dar))
  * Custom bg alerts that can be set by bg level and time of day
  * Different volume profiles to be chosen from (Silent, vibrate, ascending, medium, high)
  * Snooze on notification dismiss
  * Persistent until snoozed
  * User can choose different sounds for different levels
  * Missed reading alerts
  * Smart snoozing on alerts (If you have previously snoozed an alert and its about to alarm again, if you are trending in the proper direction it will defer alarming, User toggle-able)
  * Smart alerting on alerts (If you have previously snoozed an alert and its about to alarm again, but you have fallen under a different alert category, the new alert will automatically snooze, User toggle-able)
  * Noise value alerts (If your sensor seems to sending a lot of noisy values, you can be alerted, user toggle-able)
  * Rising and Falling Alerts

 * xBridge Integration ([@jstevensog](https://github.com/jstevensog))
  * xBridge Battery Monitoring
  * xBridge collection method
  * Read the awesome docs John put together [here](https://github.com/jstevensog/wixel-sdk/blob/master/apps/xBridge2/xBridge2.pdf)
  * ^^Did you read it yet?? Because you should, its great!

 * Offline Pebble Integration ([@jstevensog](https://github.com/jstevensog))
  * Special thanks to Kevin Lee, Kate Farnsworth and Christine Deltrap (whos work this is based off of!)
  * Download and install it [here](https://github.com/jstevensog/xDrip-pebble/blob/master/build/xDrip-pebble.pbw)
  * Repo for the pebble watch face can be found [here](https://github.com/jstevensog/xDrip-pebble)
  

 * Statistics/Reports in app ([@AdrianLxM](https://github.com/AdrianLxM) with work from [@mgranberry](https://github.com/mgranberry))
  * Day, yesterday, 30 day and 90 graphs and statistics
 
 * SparkLine in Persistant notification and Widget background ([@mgranberry](https://github.com/mgranberry))
  * small graph will display in notification if you tell the app to run in the foreground
  * widget now has a graph as its background

 * Barcode scanning!!([@mgranberry](https://github.com/mgranberry) and of course [@ktind](https://github.com/ktind) & the nightscout team who did the initial work!)

 * Adjustments to function on smaller Screens (watches)

 * Ability to upload to Dexcoms servers (Does not yet include the ability to send invites)

 * Stability Improvements

 * Performance Improvements

 * Preferences clean up

 * Smarter device scanning

 * Clicking widget now opens the application ([@AdrianLxM](https://github.com/AdrianLxM))

 * Version number in status screen ([@AdrianLxM](https://github.com/AdrianLxM))

 * Rest interface updated to use the proper url formatting ([@mgranberry](https://github.com/mgranberry))

 * Wakelock improvements([@AdrianLxM](https://github.com/AdrianLxM) & [@bhandfast](https://github.com/bhandfast) & [@mgranberry](https://github.com/mgranberry))

 * BugFixes
  * Fix ability to backfill unsent data
  * Fix an issue where a certain arrow may show incorrectly when paired with Dexcom share
  * Fix a crash that occurred when numbers were typed in for high/low alert values with certain android keyboards
  * Fix an issue where the phone may fall asleep immediately after retrying new data from the dex share
  * Fix some typos
  * Fix an issue where noise was not being persisted properly
  * Fix an issue where dexcom share was sending age adjusted raw data to nightscout
  * Fix an issue where below 40 would show 40 rather than LOW
  * Fix an issue where certain phone themes were making the menu hard to read
  * Fix an issue the latest android os would have trouble scanning


#### Confused about some of the settings?
 - Check out some of the info I have started to put together on them [here](https://github.com/StephenBlackWasAlreadyTaken/xDrip/wiki/Settings)

#### Find anything Wrong? Any Crashes?
 - Please File an issue [here](https://github.com/StephenBlackWasAlreadyTaken/xDrip/issues) and be sure to start the description with [BETA]