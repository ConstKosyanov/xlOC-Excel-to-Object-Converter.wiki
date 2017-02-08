# Welcome to the XLOC wiki!
xlOC - "Excel to Object Converter" is a utility for bi-directional convertion xlsx files to user defined classes.
## How to use
### Prepare class for covertion
1. Declare required properties;
1. Mark them by [[xlField]] attribute, and define required parameters;

####  [Example class](https://github.com/ConstKosyanov/xlOC-Excel-to-Object-Converter/blob/master/UnitTests/TestExcelClass.cs)

### Implement conversion
1. In the xlConverter  static methods choose a conversion source: file, stream or buffer;
1. If it necessary pass a [[configuration|XLOCConfiguration]] object;
1. Call `ReadToEnumerable` or `ReadToArray` or `ReadToGroup` method and pass your class as generic paramether;

#### [Examples of import from tests](https://github.com/ConstKosyanov/xlOC-Excel-to-Object-Converter/blob/master/UnitTests/xlClassImportTester.cs)

### See also
* [[Samples]]
* <https://msdn.microsoft.com/library/office/bb448854.aspx>