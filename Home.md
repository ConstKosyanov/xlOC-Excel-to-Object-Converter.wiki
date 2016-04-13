# Welcome to the XLOC wiki!
XLOC - "Excel to Object Converter" is a utility for bi-directional convertion xlsx files to user defined classes.
## How to use
### Prepare class for covertion
1. Declare new class that implements IxlCompatible interface;
1. Declare required properties;
1. Mark them by [[xlField]] attribute;

### Implement convertion
1. In static methods of xlConverter choose convertion source: file or stream;
1. If it necessary pass [[configuration|XLOCConfiguration]] object;
1. Call ReadToEnumerable(or Array) method and pass your class as generic paramether;

### See also
* [[Samples]]
* <https://msdn.microsoft.com/library/office/bb448854.aspx>