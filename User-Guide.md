

# User Actions Overview

The application recognizes the following user actions:
* Swipe left
-- Generally for navigation
* Swipe right
-- Generally for navigation
* Swipe up
-- Generally to go to settings
* Swipe down
-- Blank the screen or change from day to night mode in EUC displays
* Button Press
-- Generally back
* Long Button Press
-- Connect / Disconnect from last used wheel
* Tap
* Double Tap
* Long Tap

# Screens
## [Main Screen](https://github.com/enaon/eucWatch/tree/main/P8/main)
* Day of Month, Day of Week, Battery percentage
* Time
* the words "EUC Watch"
### Navigation
* Up to settings
* Down turns off screen
* Left to Gadget Bridge features (notifications, etc)
* Right to EUC Dashboard
* Button press to EUC Dashboard or Screen Off
## [EUC Dashboard](https://github.com/enaon/eucWatch/tree/main/P8/dash)
* Quick Look
  * Temp (??), Current (??), Battery Percentage
  * Current Speed (Large number)
* Detailed Stats
  * Temp (??), EUC Battery Percentage
  * Avg Speed, RunTime (Current??)
  * Trip Distance, Total (Odometer)
### Navigation
* Simple
  * Up to Settings
  * Down Detailed Stats
  * Left to Main Screen
  * Right to EUC Dashboard Settings (Or if disconnected from wheel, to Garage)
  * Button toggle screen On/Off (or special function if set: example Horn)
* Digital
  * Up to Settings
  * Down to Quick Look
  * Left to Main Screen
  * Right to EUC Dashboard Settings (Or if disconnected from wheel, to Garage)
  * Button toggle screen On/Off (or special function if set: example Horn)
### EUC Dashboard Settings
* Left/Right to toggle between "Options" and "Advanced"
* Options provides:
  * Light On/Off/Strobe
  * Horn Enable/Disable (When enabled, watch button beeps wheel)
  * EUC World Connect
    * Long press results in "Not Available"; unsure how to use.
  * Haptic Alert configuration (receive vibration alerts due to speed, current, temp, or battery levels)
    * Tap in upper right corner of text box to increase number, in upper left corner to decrease number
    * It's unclear what changing the "Resolution" setting does.
* Advanced settings depend on EUC specific module.
## [Settings](https://github.com/enaon/eucWatch/tree/main/P8/settings)
Generally tap these buttons to change them:
* Bluetooth (Shows as Airplane if bluetooth radio is currently off)
  * Enable/Disable Console (??)
  * Enable/Disable Gadget Bridge connection
  * Enable/Disable ... Watch (??)
  * Musical Note (Nothing happens when tapped?)
* Paint Brush (??)
* Alarm Toggle
* Vibrate  (??)
* Arrow over a Dot toggle
* Brightness (toggle from 1 -> 10 -> 1)
* Flashlight (??)
* Info - Provides watch/firmware specific info and Restart/Shutdown options
* Alarms
  * Provides 3 time based alarms
  * Tap to enable/Disable an alarm
  * Long Tap to set? Unclear how to set.
### Navigation
* Up - to main screen
* Down - to main screen
* Left - to main screen
* Right - Toggle between Settings and Apps
  * Apps can be customized via the Web loader used for installation, but include Calculator, Insect Repellent (??), an Conway's Game of Life, and the Hello World example
* Button Press - to main screen
## Gadget Bridge Functions
I think everything on this screen requires connection to the Gadget Bridge app on android. See [Issue #6](https://github.com/enaon/eucWatch/issues/6) for instructions on connecting to Gadget Bridge. Those instructions should move to this wiki.