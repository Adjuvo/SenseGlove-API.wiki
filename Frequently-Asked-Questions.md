**Q: Why do I need to use a separate executable to communicate with the gloves?**

A: Its main function is to save work for 3rd party developers: SenseCom is meant to show end-users the device status and to handle calibration, without you having to build this functionality into your application.

It also takes a few seconds to establish a connection with the gloves (especially when dealing with Bluetooth) and to get some initial device data. By running a separate executable, this task will only need to be performed once, as opposed to every time you start up or reset your application.

**Q: Can I create an application that doesn't need a separate program to run?**

A: Yes, you can include the SGConnect library into your project, which will allow you to start its background process to exchange data with your gloves. Keep in mind that your application should then also properly dispose of these resources when your program no longer needs it. You can find a helpful [code reference on this wiki](https://github.com/Adjuvo/SenseGlove-API/wiki/SGConnect-Overview#sgconnect-functions), and  an example C++ implementation in the [C++ Standalone Folder](https://github.com/Adjuvo/SenseGlove-API/tree/master/Examples/CppStandaloneProject).