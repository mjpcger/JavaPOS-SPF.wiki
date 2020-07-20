
This release has better support for Linux and support for additional device classes:
* The simulator scripts are able to run under Linux if a Tcl/Tk interpreter with name _wish_ is available.
* Support for native serial IO via JNA has been added for Linux and other operating systems that provide a compatible API.
Only the OS calls _open_, _close_, _read_, _write_, _poll_ and _system_ must be supported with open modes o, 1, and 2 for read, write and update, poll with struct pollfd { int fd; short events; short revents; } array, all parameters int, byte array (read, write) or String (open, system). Setting serial parameters will be made via configurable command line parameters (optional property file _de.gmxhome.conrad.JNALinux.JnaLinuxSerial.properties_).
* Support for device class BumpBar has been added. In combination with RemoteOrderDisplay, it should be possible to make JavaPOS services that support handheld devices with display and keyboard within an FM network controlled by a base station (e.g. systems from [Orderman®](http://www.orderman.com/)), implementing hydra devices for RemoteOrderDisplay and BumpBar. Therefore, this seems to be a good enhancement to extend the usability of JavaPOS-SPF for such devices.
* Support for device classes Gate, ItemDispenser, Lights, MotionDetector and SignatureCapture has been added. A new sample implementation for a hydra device supporting these device classes has been added as well.

##  Details for Serial IO on Linux And Other Supported Unix-Like Operating Systems

To support serial IO on Linux and Unix-like operating systems, you can use JNA. JavaPOS-SPF provides class JnaLinuxSerial (in addition to adaptors for jSSC and jSerialCom), which uses a property file for specific stty settings. Here a brief description of that file:

###  Default property values in _de.gmxhome.conrad.JNALinux.JnaLinuxSerial.properties_

Here the default values supported via property file for SerialIO via JNALinux:
* __STTYPREFIX__: Part of the command to set serial IO parameters. Default: _stty raw -echo_
* __BD1200__: Command switch for baud rate 1200. Default: ___1200___
* __BD4800__: Command switch for baud rate 4800. Default: ___4800___
* __BD9600__: Command switch for baud rate 9600. Default: ___9600___
* __BD19200__: Command switch for baud rate 19200. Default: ___19200___
* __BD38400__: Command switch for baud rate 38400. Default: ___38400___
* __BD57600__: Command switch for baud rate 57600. Default: ___57600___
* __BD115200__: Command switch for baud rate 115200. Default: ___115200___
* __BD128000__: Command switch for baud rate 12800. Default: \*
* __BD256000__: Command switch for baud rate 25600. Default: \*
* __CS7__: Command switch for data size of 7 bit. Default: ___cs7___
* __CS8__: Command switch for data size of 8 bit. Default: ___cs8___
* __SB1__: Command switch for one stop bit. Default: ___-cstopb___
* __SB2__: Command switch for two stop bits. Default: ___cstopb___
* __PARNO__: Command switches for no parity. Default: ___-parenb___
* __PARODD__: Command switches for odd parity. Default: ___parenb parodd___
* __PAREVEN__: Command switches for even parity. Default: ___parenb -parodd___
* __PARMARK__: Command switches for mark parity. Default: \*
* __PARSPACE__: Command switches for space parity. Default: \*

There is to entry for the command suffix, the suffix is always _" < " + com\_port\_name_ and should be acceptable for all
Unix-like operating systems.

\* An empty default means this property is not supported by default. If any OS should support the specific value
or if other command switches are necessary for a specific parameter, create a property file that contains name / value
pairs for all parts of the command that need to be changed.

