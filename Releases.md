# Release 1.0.0

This is the first release. Not fully tested, but more or less working as expected. Especially the sample code may contain bugs. Even if I am testing with some test applications, not the whole functionality has been tested in all combinations of possible error conditions.

# Release 1.1.0

This release will be a bug fix release with some minor functional extensions:
* CashDrawer method **waitForDrawerClose()** without parameters will be added to the **CashDrawerInterface**. It will be called whenever **waitForDrawerClose(beepTimeout, ...)** throws a **JposException** with error code 0 (this is the new default implementation). While the old method has to create the error beeps itself, the new method has only to wait until the drawer state changes. The CashDrawerService object performs the error beeps after beepTimeout in the meantime.
* New methods added to **ScaleInterface** to allow **doPriceCalculating**, **readWeight** and **readLifeWeightWithTare** to be implemented with validation and finalization methods, the latter called synchronously or asynchronously using a JposInputRequest object as parameter. In many cases, this simplifies the service implementation.
* A lot of bug fixes. For details, see the commit comments, starting at 2019-11-02.
