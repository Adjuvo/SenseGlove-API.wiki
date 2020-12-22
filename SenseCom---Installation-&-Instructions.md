This guide deals with installing and working with the SenseCom executable.

# Installation

## Windows
1. Download the GitHub repository via your preferred method.
2. You will need a Visual C++ package to be able to use the library, which you can [download](https://aka.ms/vs/16/release/vc_redist.x64.exe) or find in the [SenseCom/Win](https://github.com/Adjuvo/SenseGlove-API/tree/master/SenseCom/Win) folder. If you're developing with C++, you'll likely have this installed already.
3. Run SenseCom.exe in the [SenseCom/Win](https://github.com/Adjuvo/SenseGlove-API/tree/master/SenseCom/Win) folder.

## Linux
1. Download the GitHub repository via your preferred method.
2. Right click the SenseCom.x86_64 in the [SenseCom/Linux](https://github.com/Adjuvo/SenseGlove-API/tree/master/SenseCom/Linux) folder go to the permissions tab, and select _"allow running as executable"_. 
3. Ensure that you have set the permissions for SenseCom to use your serial ports via the _"sudo adduser $USER dialout"_ command.
4. Run SenseCom.x86_64 [SenseCom/Linux](https://github.com/Adjuvo/SenseGlove-API/tree/master/SenseCom/Linux)

# Instructions
_Basic instructions - showing a basic UI_

When the icons show only an outline, the device is not (yet) connected. This occurs when first starting up SenseCom and when disconnecting a device. When the icon is blue, the device is connected and is tracking.

You can right click on any connected device to open up a context menu. You can use this menu to identify the device by having it give a short haptic pulse. It also allows one to access a device details window.

### Device Details
This window shows all generic information stored on SenseGlove devices, such as serial number, firmware version and deviceType. Alongside of these details are its connection state, address, the amount of sensor packets received and feedback packets sent.


## Firmware Updates
The exclamation mark on the SenseCom UI indicates that your device is running on an older firmware version. (The current expected version being v4.8 and above). This should not affect the main functionality of your device, as we keep the API backwards compatible as far as possible.

We are planning to have SenseCom handle firmware updates in the future. For now, if you wish to update your SenseGlove firmware, you can find instructions at; https://github.com/Adjuvo/firmware-releases. However, if you're not experiencing any issues with your glove hardware, we recommend leaving it as is.

