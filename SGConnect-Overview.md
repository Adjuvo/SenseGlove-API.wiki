This page deals with the inner workings of the SGConnect library, how you can use it and what that means for SenseCom.

# The SGConnect Library
This library is used to start up and dispose of a background process, which will search for and exchange data with SenseGlove devices. Every 5 milliseconds, a device's latest data will be written to a specific block of [Shared Memory](https://en.wikipedia.org/wiki/Shared_memory) and any haptic commands in that memory are sent to the device. From this Shared Memory, we can check if the SGConnect process is running on the system: There can be only one process active on the system at any time.

There is little to no data processing happening on the SGConnect side: "Packets" are passed directly between the device(s) and Shared Memory. These packets can then be parsed by any version of the SenseGlove Core Library into useable classes and structs.


This method for communication grants the following benefits:
- Any number of programs can interface with a SenseGlove device at the same time. As opposed to only one process opening the connection and locking it for other programs.
- No matter how quickly one or more processes write their haptic commands, the library will only send commands at a fixed update rate. There is no possibility to overload the hardware with too many commands.
- There is no multi-threading or platform-dependent protocols required in any of the Core libraries.
- Different programming languages can access the same Shared Memory and process the 'raw' data therein.

Because no device-specific data is parsed on the SGConnect side, it automatically supports new hardware: So long as a device uses a supported protocol (Bluetooth, USB) and can respond to two commands, it can be detected by the SGConnect library. Only when a different protocol is used will the SGConnect library need to be updated. Of course, the Core library will still need to be updated to provide an interface for new devices, and the SenseCom UI will need to be updated to give it a proper icon.

# SenseCom and SGConnect
SenseCom is essentially a user-interface around the data received from the SGConnect process. It will neatly initialize and dispose of this process, so a 3rd party program won't have to. Through the SGCore libraty, SenseCom shows the icons and connection states of your SenseGlove devices. 

You can read more about SenseCom on [its page](https://github.com/Adjuvo/SenseGlove-API/wiki/SenseCom---Installation-&-Instructions).

# Running your project without SenseCom
It is possible to use the SenseGlove API without relying on the SenseCom executable; which is what we refer to as a 'Standalone' project. Perhaps your program already shows device connections, or perhaps you have too many windows. Whatever the reason, if you include the SGConnect library in your project, the same way you would include the SGCore library, you will be able to run without SenseCom by calling two functions.

## Multiple programs using SGConnect
Building your application to be 'standalone' does not exclude you from using SenseCom. You can still run it while your program is active if you want a closer look as to what's going on inside the library. Vice versa, you can start up your program while SenseCom is running without interfering with device connections.

It is possible to run SenseCom and any combination of programs (that use the SGConnect library) at the same time. However, the first process to Initialize the scanning process will be the one to keep it alive. If that program is shut down, the scanning resources will go out of scope. This means that other processes that are still running will no longer have access to the latest data, and no haptics will be sent.


# SGConnect Functions
After importing the SGConnect library into your project, use a combination of these functions to manage our connection resources. The intended use is that you call the Init() function when you want to start using SenseGlove devices (usually during startup), and that you call the Dispose() function when you're done using them (usually during shutdown). That's all there is to it. Do note that all functions exist in the SGConnect namespace.

### SGConnect::ScanningActive() : bool
Returns true if there is already an SGConnect background process running anywhere on the machine. This function is also called during the Init() function.

### SGConnect::Init() : int
Attempts to initialize the scanning process. If the return value is 1 or greater, it succeeded. However, it will take a few seconds before any devices are connected and detected!
|Init value|Meaning|
|---|---|
|-1|The current system is missing dependencies that SGConnect relies on. Refer to the [SenseCom installation](https://github.com/Adjuvo/SenseGlove-API/wiki/SenseCom---Installation-&-Instructions) page for more details.|
|0|Could not initialize scanning, as it was already initialized from either this process or another process.|
|1|Succesfully initialized the scanning process.|

### SGConnect::Dispose() : int
Disconnects from all devices, and cleans up unmanaged resources. Can only be successfully called from the process that Initialized the scanning process. 

**Important Note**: This function is blocking, and it will take a few seconds to enforce a disconnect, especially when dealing with Bluetooth connections.
|Dispose value|Meaning|
|---|---|
|-1|The current system is missing dependencies that SGConnect relies on. Refer to the [SenseCom installation](https://github.com/Adjuvo/SenseGlove-API/wiki/SenseCom---Installation-&-Instructions) page for more details.|
|0|Could not dispose of the scanning resources; either it is not yet running, or a different process is responsible for it.|
|1|Succesfully disposed of the scanning process and its resources.|

### SGConnect::ScanState() : int
A more extensive version of the ScanningActive() function. it returns an integer value that represents more details about the SGConnect background process that might be running. If the value is 1 or greater, a background process is indeed active.

|ScanState value|Meaning|
|---|---|
|-3|An unknown error occurred while checking the scanning state. Something is wrong, and we can't be certain anything is running.|
|-2|There is currently no scanning active, but either the Dispose() function was not called last time, or the program crashed.|
|-1|The current process was the one to start up the scanning process, but it is in the middle of a shutdown.|
|0|No scanning is active from this process, or any other on the system.|
|1|Scanning is active, and it was initialized from this process.|
|2|Scanning is active, but was initialized from a different process.|

### SGConnect::LibraryVersion() : string
Returns a string representation of the SGConnect version in this binary. For example: _"SGConnect C++ Library v1.2.2"_. This function is mainly used for debugging purposes.