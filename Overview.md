# How To Use The Framework

There are some requirements that must be fulfilled to use this framework:
* Java RE, version 1.7 or above as runtime environment,
* JavaPOS, version 1.15, from <a href="https://search.maven.org/search?q=org.javapos">https://search.maven.org/search?q=org.javapos</a> as JavaPOS base,
* Log4Pos, version 1.0.1, from <a href="https://github.com/mjpcger/Log4pos">Log4pos</a> for logging,
* jSerialComm, version 2.6.2, from <a href="https://fazecast.github.io/jSerialComm/">https://fazecast.github.io/jSerialComm/</a> for serial IO. Alternatively, JNA version 5.5.0 from <a href="https://github.com/java-native-access/jna">https://github.com/java-native-access/jna</a> can be used in case of Windows OS, or jSSC version 2.7.0 from <a href="https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/java-simple-serial-connector/jSSC-2.7.0-Release.zip">https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/java-simple-serial-connector/jSSC-2.7.0-Release.zip</a> if a Java version < 9 will be used.

To create a jar file from source, you can use tools like the java compiler and an archive generator like 7zip, an IDE like Eclipse or IntelliJ Idea or a build tool.
 
# Supported Device Classes

The following device classes are supported by JavaPOS-SPF 2.0.3:

Belt, BillAcceptor, BillDispenser, Biometrics, BumpBar, CashChanger, CashDrawer, CAT, CheckScanner, CoinAcceptor, CoinDispenser, ElectronicJournal, ElectronicValueRW, FiscalPrinter, Gate, HardTotals, ImageScanner, ItemDispenser, Keylock, Lights, LineDisplay, MICR, MotionSensor, MSR, PINPad, PointCardRW, POSKeyboard, POSPower, POSPrinter, RemoteOrderDisplay, RFIDScanner, Scale, Scanner, SignatureCapture, SmartCardRW and ToneIndicator.

In other words: Currently, JavaPOS-SPF supports development for all device classes specified in UPOS 1.15.

# Sample Service Objects

Some sample implementations, together with TCL scripts simulating a POS device, are available now. To use the device simulators, you can use any TCL interpreter version 8.5 or above. Since you need some Tcl extensions for some of the interpreters, the recommended source of a tcl interpreter is BawtTcl:

<a href="http://www.bawt.tcl3d.org/download.html">http://www.bawt.tcl3d.org/download.html</a> (look for Tcl-BI - Windows installer on this page).

If you like to use a different Tcl interpreter: The UDP sample implementations use the TCL UDP extension. You can download it separately from <a href="https://sourceforge.net/projects/tcludp/">https://sourceforge.net/projects/tcludp/</a>.

# JavaDoc

You can find the JavaDoc pages <a href="https://mjpcger.github.io/JavaPOS-SPF/JavaDoc/index.html">here</a>.

# Testing Service Objects

To test service objects, you can use any POS application that supports the use of JavaPOS service objects conforming to the UPOS standard, up to version 1.15. In addition, you can use JavaPOS test tools, e.g.
* JavaPOS POSTest (<a href="https://sourceforge.net/projects/postest/files/latest/download">https://sourceforge.net/projects/postest/files/latest/download</a>),
* JavaPOS POSTest2 (<a href="https://sourceforge.net/projects/javapospostest2/files/latest/download">https://sourceforge.net/projects/javapospostest2/files/latest/download</a>).
* JavaPOS POSTest2 (my fork, <a href="https://github.com/mjpcger/JavaPOS-POStest-2">https://github.com/mjpcger/JavaPOS-POStest-2</a>).

Unfortunately, both POSTest tools do not support all device classes listed above. In addition, the original POSTest2 cannot be used to test LineDisplay devices and both devices have problems with shareable devices and - for some device classes - with asynchronous IO.

However, most of these problems have been solved in my fork of POSTest2, but there remain some restrictions, e.g.:

* Several tests cannot be performed due to plausibility checks that disallow testing of correct error handling.
* Correct event handling cannot be tested while long-running synchronous operations are active. For example, the CashDrawer method WaitForDrawerClose blocks the complete GUI, inclusive event handling.

To solve these problems, I started to develop the test suite JavaPOS-SPF-Test with GUI, multi-threading and reduced plausibility checks. See <a href="https://github.com/mjpcger/JavaPOS-SPF-Test">https://github.com/mjpcger/JavaPOS-SPF-Test</a> for more details. All devices supported by JavaPOS-SPF are supported by JavaPOS-SPF-Test as well.

# Further Comments

Even if UPOS / JavaPOS is a great advantage compared with native, vendor specific solutions, there are some points I would like to have changed in the future:

* FiscalPrinter: An important property is missing: **VatIDList** should be a property that contains a comma separated list of all valid VatIDs if **CapHasVatTable** is true. Otherwise, this property should be empty. In the meantime, it is difficult to find out which VatID values the fiscal printer supports. The UPOS committee should discuss this idea. Alternatively, such a list should be accessible via method **getData**, using a new constant, e.g. **FPTR_GD_VAT_ID_LIST** should be the recommended way to retrieve such a list.
* General: If decimal values shall be passed as strings, the format is not clearly specified: Shall they be passed as strings with decimal point or decimal comma or with an implicit decimal, e.g. assuming there are always 2, 3 or 4 decimals, depending on what kind of value it is? For example, to pass a value of 1.23 EUR, shall I pass "1.23" or "12300" (Currency representation)? Due to chapter 1.3.4 of the UPOS specification, probably "12300" is the valid representation (is a String parameter or String property "text usage"? What means "sometimes" in that context?). Even if this makes some sense for JavaPOS, it is nonsense for OPOS and .NET implementations, where generic conversion of Currency results in a string with decimal point. In addition, many FiscalPrinter service implementations use or expect decimal points in currency strings, and note 3 in chapter 10.4.26 and 15.4.48 implies that at least for currencies with zero decimals, a value of 123 will be passed as "123" in a string, not as "1230000".
* General: Values of type currency will always be stored as 64-bit integer values with implicit 4 decimals. Even if the precision of a device supports less decimals or if the corresponding value itself can only have less decimals (e.g. MediumSize of an electronic journal device), the value will always be stored with implicit 4 decimals: 1234 Yen as 12340000 as well as 12.34 Euro as 123400 or 1000000000 byte as 10000000000000.

However, since OMG (the provider of the UPOS specification) is currently working on UPOS version 2 which shall have a completely different architecture, these wishes will be probably never be realized.