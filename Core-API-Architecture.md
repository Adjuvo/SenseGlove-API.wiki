(WIP)

A guide on the core library architecture, and its namespaces.

- There exists a static list of SGDevices in the DeviceList class. Whenever one requests access to new devices, that's when shared memory is checked. Objects returned through DeviceList (or via class-specific methods, such as SenseGlove.GetSenseGloves() ) are passed by reference; meaning that a device is only parsed once and not copied. You're free to either cache this object or request it every time you need it.