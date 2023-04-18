The next release shall contain support for device class **PointCardRW** to complete support for all device classes specified in UPOS 1.15. 

In addition, all device classes supported by jpos 1.15 will be prepared to work with jpos 1.16 as well. Therefore, a specific jar file - **Jpos116Dummy.jar** - will be provided: It will contain a JavaPOS 1.16 implementation for device classes **Lights** and **POSPower** as well as the corresponding interfaces **LightsConst** and **POSPowerConst**. Until an official implementation for jpos 1.16 becomes available, this should be enough because **Lights** and **POSPower** are the only device classes that have been changed since jpos 1.15.

To ensure that these implementations override the corresponding implementations of jpos1.15, this jar file must be within the class path before the jpos 1.15 jar file. When an official jpos 1.16 jar file will be available, **Jpos116Dummy.jar** should be removed from the class path.
