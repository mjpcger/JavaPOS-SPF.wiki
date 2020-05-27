# How To Use The Framework

There are some requirements that must be fulfilled to use this framework:
* Java RE, version 1.6 or above as runtime environment,
* JavaPOS, version 1.14, from <a href="https://github.com/JavaPOSWorkingGroup">https://github.com/JavaPOSWorkingGroup</a> as JavaPOS base,
* Apache Log4j, version 1.2.7, from <a href="http://www.apache.org/dyn/closer.cgi/logging/log4j/1.2.17/log4j-1.2.17.zip">http://www.apache.org/dyn/closer.cgi/logging/log4j/1.2.17/log4j-1.2.17.zip</a> for logging,
* jSerialComm, version 2.6.2, from <a href="https://fazecast.github.io/jSerialComm/">https://fazecast.github.io/jSerialComm/</a> for serial IO. Alternatively, JNA version 5.5.0 from <a href="https://github.com/java-native-access/jna">https://github.com/java-native-access/jna</a> can be used in case of Windows OS, or jSSC version 2.7.0 from <a href="https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/java-simple-serial-connector/jSSC-2.7.0-Release.zip">https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/java-simple-serial-connector/jSSC-2.7.0-Release.zip</a> if a Java version < 9 will be used.

To create a jar file from source, you can use tools like the java compiler and an archive generator like 7zip, an IDE like Eclipse or IntelliJ Idea or a build tool.

Even it was possible to retrieve a binary version of JavaPOS from <a href="http://monroecs.com/unifiedpos.htm">monroecs</a>, this download seems to be no longer available. Therefore, here are the steps to create the JavaPOS binaries from source:

<ul>
<li/>First retrieve the sources from <a href="https://github.com/JavaPOSWorkingGroup">Github</a>. You need contents of the repositories
<a href="https://github.com/JavaPOSWorkingGroup/javapos-contracts">javapos-contracts</a>, 
<a href="https://github.com/JavaPOSWorkingGroup/javapos-config-loader">javapos-config-loader</a> and
<a href="https://github.com/JavaPOSWorkingGroup/javapos-controls">javapos-controls</a>.
<li/>Create a folder with two sub-folders: <b>src</b> and <b>resources</b>.
<li/>From all three repositories, extract the contents of <b>src/main/java</b> to the <b>src</b> folder.
<li/>From <b>javapos-config-loader</b>, extract the contents of <b>src/doc</b> and of <b>src/main/resources</b> to the <b>resources</b> folder.
<li/>Start IntelliJ Idea, create a project via <i>File -> New -> Project from existing sources...</i>:
 <ul>
 <li/>Select the folder which contains the <b>src</b> and <b>resources</b> folder you created and filled previously, press <b>OK</b>.
 <li/>Select <i>Create from <u>e</u>xisting source</i>, press <b>Next</b>.
 <li/>Press <b>Next</b> (let project name, location and format unchanged). Answer <b>Yes</b> to the question if you would like to overwrite
 the project folder.
 <li/>Press <b>Next</b> (let the src folder marked).
 <li/>Press <b>Next</b> (you cannot add any library here).
 <li/>Press <b>Next</b> (let the src folder marked).
 <li/>Rename the module to <b>jpos114</b> (use a different module name if the JavaPOS version is not 1.14), press <b>Next</b>.
 <li/>Select the JDK you like to use, press <b>Next</b>.
 <li/>Press <b>Finish</b> (no frameworks detected).
 </ul>
 <li/>In the new project, adjust several settings via <i>File -> Project Structure...</i>:
 <ul>
 <li/>In the <i>Project</i> area, select the <i>Project language level</i>. I recommend level 6 to be compatible to most POS applications.
 <li/>In the <i>Libraries</i> area, add a Java library. Select all jar files from the folder where you stored the <b>Xalan-j</b> binaries
 previously and let it be added to your jpos module. Rename it to <i>xalan-xerces</i>, press <b>Apply</b>.
 <li/>In the <i>Artifacts</i> area, add <i>JAR -> From modules with dependencies...</i>:
  <ul>
  <li/>Select <i>copy to the output directory and link via manifest</i>.
  <li/>Let the manifest file directory unchanged and press <b>OK</b>.
  </ul>
 <li/>Now you can short the output directory, replace <i>out/...</i> for example by <i>jar</i>.
 <li/>In the <i>&lt;output root&gt;</i> column:
  <ul>
  <li/>Select the .jar entry (e.g. <i>jpos114.jar</i>) and add (+) <i>Directory Content</i>. Select the
  <b>resources</b> folder.
  <li/>Select the xalan-j library, remove (-) it from the output directory. You can skip this step if it is not important to suppress copying of
  the xalan-j jar files to the output directory.
  </ul>
 <li/>Press <b>OK</b> to finish project structure adjustments. 
 </ul>
 <li/>Create the jar file via <i>Build -> Build Artifacts... -> &lt;name of artifact&gt; -> Build</i>.
 <li/>You can find the binaries in the artifact output directory. If you renamed it as described, it will be folder <b>jar</b>. 
</ul>
 
# Supported Device Classes

The following device classes are supported by JavaPOS-SPF:

CashDrawer, CAT, CoinDispenser, ElectronicJournal, FiscalPrinter, Keylock, LineDisplay, MICR, MSR, POSKeyboard, POSPrinter, RemoteOrderDisplay, Scale, Scanner and ToneIndicator.

# Sample Service Objects

Some sample implementations, together with TCL scripts simulating a POS device, are available now. To use the device simulators, you can use any TCL interpreter version 8.5 or above. If you do not have a TCL interpreter on your development system, you can find a stand-alone interpreter here:

<a href="http://sourceforge.net/projects/twapi/files/Tcl%20binaries/Tclkits%20with%20TWAPI/tclkit-cli-8_6_6-twapi-4_1_27-x64-max.exe/download">http://sourceforge.net/projects/twapi/files/Tcl%20binaries/Tclkits%20with%20TWAPI/tclkit-cli-8_6_6-twapi-4_1_27-x64-max.exe/download</a>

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
* Correct event handling and cannot be tested while long-running synchronous operations are active. For example, the CashDrawer method WaitForDrawerClose blocks the complete GUI, inclusive event handling.

To solve these problems, I started to develop the test suite JavaPOS-SPF-Test with GUI, multi-threading and reduced plausibility checks. See <a href="https://github.com/mjpcger/JavaPOS-SPF-Test">https://github.com/mjpcger/JavaPOS-SPF-Test</a> for more details. All devices supported by JavaPOS-SPF are supported by JavaPOS-SPF-Test as well.

# Further Comments

Even if UPOS / JavaPOS is a great advantage compared with native, vendor specific solutions, there are some points I would like to have changed in the future:

* FiscalPrinter: The constants <b>FPTR_AC_SEK</b>, <b>FPTR_CC_SWEDEN</b>, <b>FPTR_S_JOURNAL_SLIP</b>, <b>FPTR_S_RECEIPT_SLIP</b>, <b>FPTR_AT_DISCOUNT</b> and <b>FPTR_AT_SURCHARGE</b> have not been defined in JavaPOS, but are defined in UPOS specification. Should be resolved by JavaPOS control programmers.
* FiscalPrinter: An important property is missing: <b>VatIDList</b> should be a property that contains a comma separated list of all valid VatIDs if <b>CapHasVatTable</b> is true. Otherwise, this property should be empty. In the meantime, it is difficult to find out which VatID values the fiscal printer supports. The UPOS committee should discuss this idea.
* General: If decimal values shall be passed as strings, the format is not specified: Shall they be passed as strings with decimal point or decimal comma or with an implicit decimal, e.g. assuming there are always 2, 3 or 4 decimals, depending on what kind of value it is? Fore example, to pass a value of 1.23 EUR, shall I pass "1.23", "12300" (Currency representation) or "123" (minimum units)? Currently, every representation could be a valid vendor-specific representation. The UPOS committee should add a rule for this case (I would prefer strings with decimal point, as generated in case of OPOS services when converting OLE-type CURRENCY values to BSTR strings).
* Scale: Constant <b>SCAL_SUE_WEIGHT_UNDERWEIGHT</b> is missing. Therefore, the corresponding status update event cannot be sent by the service. Should be resolved by JavaPOS control programmers.
