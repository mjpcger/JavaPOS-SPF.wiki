# How To Use The Framework

There are some requirements that must be fulfilled to use this framework:
* Java RE, version 1.6 or above as runtime environment,
* JavaPOS, version 1.14, from <a href="https://search.maven.org/search?q=org.javapos">https://search.maven.org/search?q=org.javapos</a> as JavaPOS base,
* Apache Log4j, version 1.2.7, from <a href="http://www.apache.org/dyn/closer.cgi/logging/log4j/1.2.17/log4j-1.2.17.zip">http://www.apache.org/dyn/closer.cgi/logging/log4j/1.2.17/log4j-1.2.17.zip</a> for logging,
* jSerialComm, version 2.6.2, from <a href="https://fazecast.github.io/jSerialComm/">https://fazecast.github.io/jSerialComm/</a> for serial IO. Alternatively, JNA version 5.5.0 from <a href="https://github.com/java-native-access/jna">https://github.com/java-native-access/jna</a> can be used in case of Windows OS, or jSSC version 2.7.0 from <a href="https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/java-simple-serial-connector/jSSC-2.7.0-Release.zip">https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/java-simple-serial-connector/jSSC-2.7.0-Release.zip</a> if a Java version < 9 will be used.

To create a jar file from source, you can use tools like the java compiler and an archive generator like 7zip, an IDE like Eclipse or IntelliJ Idea or a build tool.
 
# Supported Device Classes

The following device classes are supported by JavaPOS-SPF:

Belt, BillAcceptor, BillDispenser, BumpBar, CashChanger, CashDrawer, CAT, CoinAcceptor, CoinDispenser, ElectronicJournal, FiscalPrinter, Gate, ItemDispenser, Keylock, Lights, LineDisplay, MICR, MotionSensor, MSR, POSKeyboard, POSPrinter, RemoteOrderDisplay, Scale, Scanner, SignatureCapture and ToneIndicator.

# Sample Service Objects

Some sample implementations, together with TCL scripts simulating a POS device, are available now. To use the device simulators, you can use any TCL interpreter version 8.5 or above. If you do not have a TCL interpreter on your development system, you can find a stand-alone interpreter here:

<a href="http://sourceforge.net/projects/twapi/files/Tcl%20binaries/Tclkits%20with%20TWAPI/tclkit-cli-8_6_6-twapi-4_1_27-x64-max.exe/download">http://sourceforge.net/projects/twapi/files/Tcl%20binaries/Tclkits%20with%20TWAPI/tclkit-cli-8_6_6-twapi-4_1_27-x64-max.exe/download</a>

The UDP sample implementations use the TCL UDP extension. You can download it here:

<a href="https://sourceforge.net/projects/tcludp/">https://sourceforge.net/projects/tcludp/</a>

# JavaDoc

You can find the JavaDoc pages <a href="https://mjpcger.github.io/JavaPOS-SPF/JavaDoc/index.html">here</a>.

# Testing Service Objects

To test service objects, you can use any POS application that supports the use of JavaPOS service objects conforming to the UPOS standard, version 1.14. In addition, you can use JavaPOS test tools, e.g.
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

* FiscalPrinter: The constants <b>FPTR_AC_SEK</b>, <b>FPTR_CC_SWEDEN</b>, <b>FPTR_S_JOURNAL_SLIP</b>, <b>FPTR_S_RECEIPT_SLIP</b>, <b>FPTR_AT_DISCOUNT</b> and <b>FPTR_AT_SURCHARGE</b> have not been defined in JavaPOS, but are defined in UPOS specification. Shall be resolved by JavaPOS control programmers in next release.
* FiscalPrinter: An important property is missing: <b>VatIDList</b> should be a property that contains a comma separated list of all valid VatIDs if <b>CapHasVatTable</b> is true. Otherwise, this property should be empty. In the meantime, it is difficult to find out which VatID values the fiscal printer supports. The UPOS committee should discuss this idea.
* General: If decimal values shall be passed as strings, the format is not specified: Shall they be passed as strings with decimal point or decimal comma or with an implicit decimal, e.g. assuming there are always 2, 3 or 4 decimals, depending on what kind of value it is? For example, to pass a value of 1.23 EUR, shall I pass "1.23", "12300" (Currency representation) or "123" (minimum units)? Currently, every representation could be a valid vendor-specific representation. The UPOS committee should add a rule for this case (I would prefer strings with decimal point, as generated in case of OPOS services when converting OLE-type CURRENCY values to BSTR strings).
* Scale: Constant <b>SCAL_SUE_WEIGHT_UNDERWEIGHT</b> is missing. Therefore, the corresponding status update event cannot be sent by the service. Shall be resolved by JavaPOS control programmers in next release.
* Gate: Property GateState is missing, instead a property GetState has been specified. Sounds similar, probably a spelling error.
* Gate: Property CapRealTimeData has been specified in JavaPOS bus has not been defined in UPOS. Probably a copy-and-paste relict from a different device because the Gate device class does not know real time data.
