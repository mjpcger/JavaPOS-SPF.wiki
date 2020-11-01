
The next release will contain support for the POSPower device class. An example will be available that uses the Win32 kernel function **GetSystemPowerStatus** and **shutdown.exe** to simulate a POSPower device on Windows laptop or tablet devices.

In addition, a new UDP processor class designed especially for UDP clients will be available. The current implementation of the UDP IO processor will be replaced by a new version derived from the UDP client class to avoid license problems.

A new sample UDP cash drawer device will be present that can be used to test UDP IO processors.

The (inline) documentation of sample device services will contain much more useful information. At least, all configuration opportunities will be described.