(WIP)

This guide will provide some details about working with wireless SenseGlove devices.

# Before you begin
Some devices, like a wireless mouse, use a special hardware dongle to automatically connect to your PC. SenseGlove Wireless devices need to connect via your PC's Bluetooth adapter. If your PC does not have a built-in Bluetooth adapter, you can purchase an external one online for 10-20 euros.

# Pairing vs connecting
In Bluetooth communication, **_Pairing_** means creating a bond between two devices. Your PC will need to pair with a Wireless device, such as Bluetooth speakers, before it even shows up on the system. If you cannot pair your Bluetooth Device, you cannot connect to it.

Pairing involves some user interaction, as you will need to verify that you're pairing the right device for security reasons. Pairing is a process that generally only needs to be performed once. When the devices are paired, they will remember each other, even after a system shutdown. Your device will need to be on during the pairing process, but afterwards, it can be turned on/off again at your discretion. This will not affect the device's pairing. 

**_Connecting_** to a paired SenseGlove device is done via SenseCom, our communications program. SenseCom can only detect and connect to paired devices. Once connected, your device will show up in the SenseCom UI along with an icon to show it is a wireless connection. If your device does not show up, make sure the device is on, that your system's Bluetooth is turned on, and that the device is paired to your system. Once the device shows up in SenseCom, you're good to go!

## Pairing and Bluetooth performance
SenseCom will only attempt to connect to Bluetooth ports that match the signature of a SenseGlove Device. Any paired, non-SenseGlove device has no effect on the SenseGlove API.

Even if a SenseGlove device is paired, it may not necessarily be turned on. SenseCom attempts to connect to every paired SenseGlove device every few seconds to check if it is active. This process of attempting connections takes a bit of Bluetooth Bandwidth that might affect performance of your tracking. If you are noticing an increase in latency when using your wireless SenseGlove devices, you can solve this by turning on or unpairing any unused SenseGlove devices.