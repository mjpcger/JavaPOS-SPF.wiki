# How To Use The Framework

There are some requirements that must be fulfilled to use this framework:
* Java RE, version 1.6 or above as runtime environment,
* JavaPOS, version 1.14, from <a href="https://github.com/JavaPOSWorkingGroup">https://github.com/JavaPOSWorkingGroup</a> as JavaPOS base,
* Apache Log4j, version 1.2.7, from <a href="http://www.apache.org/dyn/closer.cgi/logging/log4j/1.2.17/log4j-1.2.17.zip">http://www.apache.org/dyn/closer.cgi/logging/log4j/1.2.17/log4j-1.2.17.zip</a> for logging,
* jSSC, version 2.7.0, from <a href="https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/java-simple-serial-connector/jSSC-2.7.0-Release.zip">https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/java-simple-serial-connector/jSSC-2.7.0-Release.zip</a> for serial IO.

To create a jar file from source, you can use tools like the java compiler and an archive generator like 7zip or an IDE, e.g. Eclipse or IntelliJ Idea.

# Supported Device Classes

The following device classes are supported by JavaPOS-SPF:

CashDrawer, CAT, CoinDispenser, ElectronicJournal, FiscalPrinter, Keylock, LineDisplay, MICR, MSR, POSKeyboard, POSPrinter, RemoteOrderDisplay, Scale, Scanner and ToneIndicator.

# Sample Service Objects

Some sample implementations, together with TCL scripts simulating a POS device, are available now. To use the device simulators, you can use any TCL interpreter version 8.5 or above. If you do not have a TCL interpreter on your development system, you can find a stand-alone interpreter here:

<a href="http://sourceforge.net/projects/twapi/files/Tcl%20binaries/Tclkits%20with%20TWAPI/tclkit-cli-8_6_6-twapi-4_1_27-x64-max.exe/download">http://sourceforge.net/projects/twapi/files/Tcl%20binaries/Tclkits%20with%20TWAPI/tclkit-cli-8_6_6-twapi-4_1_27-x64-max.exe/download</a>

# Testing Service Objects

To test service objects, you can use any POS application that supports the use of JavaPOS service objects conforming to the UPOS standard, version 1.14. In addition, you can use JavaPOS test tools, e.g.
* JavaPOS POSTest (<a href="https://sourceforge.net/projects/postest/files/latest/download">https://sourceforge.net/projects/postest/files/latest/download</a>),
* JavaPOS POSTest2 (<a href="https://sourceforge.net/projects/javapospostest2/files/latest/download">https://sourceforge.net/projects/javapospostest2/files/latest/download</a>).
* JavaPOS POSTest2 (my fork, <a href="https://github.com/mjpcger/JavaPOS-POStest-2">https://github.com/mjpcger/JavaPOS-POStest-2</a>).

Unfortunately, both POSTest tools do not support all device classes listed above. In addition, the original POSTest2 cannot be used to test LineDisplay devices and both devices have problems with shareable devices and - for some device classes - with asynchronous IO.

However, most of these problems have been solved in my fork of POSTest2, but there remain some restrictions, e.g.:

* Several tests cannot be performed due to plausibility checks that disallow testing of correct error handling.
* Correct event handling and cannot be tested while long-running synchronous operations are active. For example, the CashDrawer method WaitForDrawerClose blocks the complete GUI, inclusive event handling.

To solve these problems I started to develop the test suite JavaPOS-SPF-Test with GUI, multi-threading and reduced plausibility checks. See <a href="https://github.com/mjpcger/JavaPOS-SPF-Test">https://github.com/mjpcger/JavaPOS-SPF-Test</a> for more details. Keep in mind: JavaPOS-SPF-Test is currently under development and can currently not be used to test POSPrinter and FiscalPrinter. All other devices supported by JavaPOS-SPF are supported by JavaPOS-SPF-Test as well.
