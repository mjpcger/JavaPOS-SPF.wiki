# How To Use The Framework

There are some requirements that must be fulfilled to use this framework:
* Java RE, version 1.8 or above as runtime environment (version 1.8 or above for JavaPOS-SPF version 3.0.0 or above),
* JavaPOS Config Loader 4.0.0 Snapshot, from [https://oss.sonatype.org/service/local/repositories/snapshots/content/org/javapos/javapos-config-loader/4.0.0-SNAPSHOT/javapos-config-loader-4.0.0-20240705.104316-1.jar](https://oss.sonatype.org/service/local/repositories/snapshots/content/org/javapos/javapos-config-loader/4.0.0-SNAPSHOT/javapos-config-loader-4.0.0-20240705.104316-1.jar),
* JavaPOS Contracts 1.16, from [https://oss.sonatype.org/content/repositories/snapshots/org/javapos/javapos-contracts/1.16.0-SNAPSHOT/javapos-contracts-1.16.0-20231207.220726-1.jar](https://oss.sonatype.org/content/repositories/snapshots/org/javapos/javapos-contracts/1.16.0-SNAPSHOT/javapos-contracts-1.16.0-20231207.220726-1.jar) and
* JavaPOS Controls 1.16, from [https://oss.sonatype.org/content/repositories/snapshots/org/javapos/javapos-controls/1.16.0-SNAPSHOT/javapos-controls-1.16.0-20231207.231156-1.jar](https://oss.sonatype.org/content/repositories/snapshots/org/javapos/javapos-controls/1.16.0-SNAPSHOT/javapos-controls-1.16.0-20231207.231156-1.jar) as JavaPOS base (version 1.16 for JavaPOS-SPF version 3.0.0 or above). A combination of JavaPOS verfsion 1.15 and the Jpos116Dummy module can also be used as JavaPOS 1.16 replacement.
* Log4Pos, version 1.0.2, from [https://github.com/mjpcger/Log4pos](https://github.com/mjpcger/Log4pos) for logging,
* jSerialComm, version 2.6.2, from [https://fazecast.github.io/jSerialComm/](https://fazecast.github.io/jSerialComm/) for serial IO. Alternatively, JNA version 5.5.0 from [https://github.com/java-native-access/jna](https://github.com/java-native-access/jna) can be used in case of Windows OS, or jSSC version 2.7.0 from [https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/java-simple-serial-connector/jSSC-2.7.0-Release.zip](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/java-simple-serial-connector/jSSC-2.7.0-Release.zip) if a Java version < 9 will be used.

To create a jar file from source, you can use tools like the java compiler and an archive generator like 7zip, an IDE like Eclipse or IntelliJ Idea or a build tool.
 
# Supported Device Classes

The following device classes are supported by JavaPOS-SPF 3.0.1:

Belt, BillAcceptor, BillDispenser, Biometrics, BumpBar, CashChanger, CashDrawer, CAT, CheckScanner, CoinAcceptor, CoinDispenser, DeviceMonitor, ElectronicJournal, ElectronicValueRW, FiscalPrinter, Gate, GraphicDisplay, HardTotals, ImageScanner, IndividualRecognition, ItemDispenser, Keylock, Lights, LineDisplay, MICR, MotionSensor, MSR, PINPad, PointCardRW, POSKeyboard, POSPower, POSPrinter, RemoteOrderDisplay, RFIDScanner, Scale, Scanner, SignatureCapture, SmartCardRW, SoundPlayer, ToneIndicator, VideoCapture and VoiceRecognition.

In other words: Currently, JavaPOS-SPF supports development for all device classes specified in UPOS 1.15 and device classes DeviceMonitor, GraphicDisplay, IndividualRecognition, SoundPlayer, SoundRecorder, VideoCapture and VoiceRecognition from the UPOS 1.16 draft.

Device classes Lights and POSPower are supported incluing the additions specified in the UPOS 1.16 draft. 

# Sample Service Objects

Some sample implementations, together with TCL scripts simulating a POS device, are available now. To use these device simulators, you can use any TCL interpreter version 8.5 or above. Since you need some Tcl extensions for some of the interpreters, the recommended source of a tcl interpreter for Windows is BawtTcl:

[https://www.bawt.tcl3d.org/download.html](https://www.bawt.tcl3d.org/download.html) (look for Tcl-BI - Windows installer on this page).

If you like to use a different Tcl interpreter: The UDP sample implementations use the TCL UDP extension. You can download it separately from [https://sourceforge.net/projects/tcludp/](https://sourceforge.net/projects/tcludp/).

The sample implementation for the **POSPower** device class has been implemented using Java Native Access (JNA) and is designed for use in a Windows environment only. To use this sample, the corresponding JNA jar files must be present in the class path as well.

All sample implementations which support serial communication (COM port, via RS232 or USB to serial) need one of the SerialIO jar files and the corresponding jar files for serial IO or Java Native Access (JNA) as well. The name of the corresponding class, **de.gmxhome.conrad.jSSC.JSSCSerial**, **de.gmxhome.conrad.jSerialComm.JSCSerial**, **de.gmxhome.conrad.JNAWindows.JnaSerial** or **de.gmxhome.conrad.JNALinux.JnaLinuxSerial**, must be specified in jpos.xml in a property named **SerialIOAdapterClass**.

The sample implementations for device class **GraphicDisplay**, **SoundPlayer**, **SoundRecorder** and **VideoCapture** contained in **SampleVideoAudioDevice.jar** need the **VLC media player** to work as expected. You can download it from [https://www.videolan.org/vlc/index.de.html](https://www.videolan.org/vlc/index.de.html). 

# JavaDoc

You can find the JavaDoc pages [here](https://mjpcger.github.io/JavaPOS-SPF/JavaDoc/index.html).

# Testing Service Objects

To test service objects, you can use any POS application that supports the use of JavaPOS service objects conforming to the UPOS standard, up to version 1.15. In addition, you can use JavaPOS test tools, e.g.
* JavaPOS POSTest ([https://sourceforge.net/projects/postest/files/latest/download](https://sourceforge.net/projects/postest/files/latest/download)),
* JavaPOS POSTest2 ([https://sourceforge.net/projects/javapospostest2/files/latest/download](https://sourceforge.net/projects/javapospostest2/files/latest/download)).
* JavaPOS POSTest2 (my fork, [https://github.com/mjpcger/JavaPOS-POStest-2](https://github.com/mjpcger/JavaPOS-POStest-2)).

Unfortunately, both POSTest tools do not support all device classes listed above. In addition, the original POSTest2 cannot be used to test LineDisplay devices and both devices have problems with shareable devices and - for some device classes - with asynchronous IO.

However, most of these problems have been solved in my fork of POSTest2, but there remain some restrictions, e.g.:

* Several tests cannot be performed due to plausibility checks that disallow testing of correct error handling.
* Correct event handling cannot be tested while long-running synchronous operations are active. For example, the CashDrawer method WaitForDrawerClose blocks the complete GUI, inclusive event handling.

To solve these problems, I started to develop the test suite JavaPOS-SPF-Test with GUI, multi-threading and reduced plausibility checks. See [https://github.com/mjpcger/JavaPOS-SPF-Test](https://github.com/mjpcger/JavaPOS-SPF-Test) for more details. All devices supported by JavaPOS-SPF are supported by JavaPOS-SPF-Test as well.

# Further Comments

Even if UPOS / JavaPOS is a great advantage compared with native, vendor specific solutions, there are some points I would like to have changed in the future:

* FiscalPrinter: Since it is difficult to find out which VatID values the fiscal printer supports, The UPOS committee should discuss the idea to provide a comma separated list of all valid VatIDs if **CapHasVatTable** is true via method **getData**, using a new constant, e.g. **FPTR_GD_VAT_ID_LIST**.
* General: If decimal values shall be passed as strings, the format should be clearly specified: A value of 1.23 should always be represented by "1.23" (or "1.2300" if trailing zeroes will not be truncated), even if the internal representation of that value is a long containing 4 implicit digits: 12300. **Remark**: For the FiscalPrinter device class, wrapper classes are available which can be used if application and device service use different string representations of currency values.
* General: Values of type currency shall always be stored as 64-bit integer values with implicit 4 decimals in JavaPOS. It should be made clear that this also applies if the values contained therein have fewer decimal places (e.g. **MediumSize** of an **ElectronicJournal** device or amount values of a **FiscalPrinter** device with an **AmountDecimalPlaces** value < 4): Due to the 4 implicit digits, a medium size of 12345678 byte shall be stored as 123456780000, and an amount of 1.23 should be stored as 12300, even if **AmountDecimalPlaces** is 2, 3 or 4.

However, since the Object Management Group (OMG, the provider of the UPOS specification) is currently working on UPOS version 2 which shall have a completely different architecture, probably these wishes will never be realized.