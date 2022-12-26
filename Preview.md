The next version will support UPOS 1.15. The version number of JavaPOS-SPF will be incremented to 2.0.

Since Log4j version 1.2.7 (and all other Log4j versions 1.x as well) is out of date and version 2 is not fully compatible to version 1, JavaPOS-SPF will change to <a href="https://github.com/mjpcger/Log4pos">Log4pos</a>, a nearly source code compatible logging framework based on _java.util.logging_, that implements a very brief but sufficient subset of Apache log4j. Using of org.apache.log4j.Level constants is therefore deprecated, but use of the constants OFF, FATAL, ERROR, WARN, INFO, DEBUG, TRACE and ALL remains supported (but of cause requires any log4j jar file in addition to the Log4jpos jar file.

Asynchronous handling for Scale methods and asynchronous common methods will be changed to be handled the same way as for other asynchronous methods. Class OkException and method throwRequest will be removed from JposOutputRequest because they become obsolete. All deprecated methods will be removed.

New method postDirectIOProcessing defined in JposBaseDevice can be overwritten in device service implementations to get feedback after the corresponding event has been fired. This will be important whenever it is necessary to access the data and / or object component of the event after the event has been processed and perhaps changed by the application. In addition, DirectIOEvent objects will become write protected after the event has been processed by the application.

Support for device class ElectronicValueRW will be added.