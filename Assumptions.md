Here is a list of assumptions made for the current lontra-haverster implementation.

* The targeted database follows the [liger-data-access schema](https://github.com/WingLongitude/liger-data-access/tree/master/script/occurrence).
* ID values in the imported DwC-A are unique within the file.
* Each imported resource is uniquely identified (currently by the `sourcefileid` and `resource_uuid` fields).