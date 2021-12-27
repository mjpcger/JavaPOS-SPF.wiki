The next version will support UPOS 1.15 for FiscalPrinter devices.

Since currently no jpos controls are available that support UPOS 1.15 (latest supported version is 1.14), create the jar file as described for the javapos projects from JavaPOSWorkingGroup, but use my forks of javapos-controls and javapos-contracts instead until version 1.15 will be released. Alternatively, remove class de.gmxhome.conrad.jpos.jpos_base.fiscalprinter.FiscalPrinterServiceX from source before building JavaPOS-SPF.

Keep in mind: These forks contain only UPOS 1.15 implementations for the FiscalPrinter class, therefore, all implementations of devices that shall be implemented using JavaPOS-SPF except FiscalPrinter devices must use a version <= 1014999, only the FiscalPrinter device class may use a version >= 1015000 (but less than 1016000). Otherwise, these service implementations will not work with upcoming releases 1.15 or 1.16. Whenever used in any configuration with javapos versions 1.14 or less, these restrictions can be ignored.

When javapos version 1.15 from the JavaPOSWorkingGroup will become available, JavaPOS-SPF will be updated to support UPOS 1.15 for all supported devices.

In addition, support for UPOS constants that were missing in previous common controls for javapos version 1.14 has been added. Fixed javapos controls have release date 2021-10-07 (javapos 1.14.3).

Since Log4j version 1.2.7 (and all other Log4j versions 1.x as well) is out of date and version 2 is not fully compatible to version 1, JavaPOS-SPF will change to <a href="https://github.com/mjpcger/Log4pos">Log4pos</a>, a nearly source code compatible logging framework based on _java.util.logging_, that implements a very brief but sufficient subset of Apache log4j. Using of org.apache.log4j.Level constants is therefore deprecated, but use of the constants OFF, FATAL, ERROR, WARN, INFO, DEBUG, TRACE and ALL remains supported (but of cause requires any log4j jar file in addition to the Log4jpos jar file.