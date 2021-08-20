The next version will support UPOS 1.15 for FiscalPrinter devices.

Since currently no jpos controls are available that support UPOS 1.15 (latest supported version is 1.14), create the jar file as described for the javapos projects from JavaPOSWorkingGroup, but use my forks of javapos-controls and javapos-contracts instead until version 1.15 will be released. 

Keep in mind: These forks contain only UPOS 1.15 implementations for the FiscalPrinter class, therefore, all implementations of devices that shall be implemented using JavaPOS-SPF except FiscalPrinter devices must use a version <= 1014999, only the FiscalPrinter device class may use a version >= 1015000 (but less than 1016000).
