At its heart a _Data Link_ is a link between an internal object and positions within the File.

#Properties
A Data Binding has the following properties attached to it:
-a string uniquely representing the logical data that is contained (example "image_size")
-the typeof for how the data is stored internally.
-a DataBinding interface (see bellow)

##The _DataBinding_ Interface
-_getStartByte_ - returns the position of the first byte the data uses
-_getStartBitmask_ - returns a bitmask representing which of the bits in the start byte is used
-_getEndByte_, _getEndBitmask - "

##Static vs Dynamic
-A _static binding_ is one that cannot be changed (usually because changing the value would effect too many things or would corrupt the file)
-A _dynamic binding_ is one that can be changed freely to change the file.