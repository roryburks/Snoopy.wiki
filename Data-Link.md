At its heart a _DataLink_ is a link between an internal object and positions within the File.

##Properties:
A Data Binding has the following properties attached to it:
* a string uniquely representing the logical data that is contained (example "image_size")
* the typeof for how the data is stored internally.
* a __DataBinding__ interface (see bellow)
* a __LinkUI__ inteface (see bellow)


###The _DataBinding_ Interface
The __DataBinding__ interface represents the binding between the DataLink and the raw data file, executing any changes if they are allowed and performed.
* _getStartByte_ - returns the position of the first byte the data uses
* _getStartBitmask_ - returns a bitmask representing which of the bits in the start byte is used
* _getEndByte_, _getEndBitmask_ - "
* _isDynamic_ - if true, accepts data change
* _valueChanged( any)_ - Changes the value in the File based on the corresponding change in data

##The _LinkUI Interface

###Static vs Dynamic
* A _static binding_ is one that cannot be changed (usually because changing the value would effect too many things or would corrupt the file)
* A _dynamic binding_ is one that can be changed freely to change the file.