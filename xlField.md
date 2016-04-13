# XLOC.Utility.xlField
Atrttribute for map custome class on excel sheet.

##Constructor
`public xlFieldAttribute(xlContentType contentType, bool isRequired, params string[] captions)`
* [[contentType|xlContentType]] - cells type that would be used to read/write cell, default = shared string;
* isRequired - uses in sheet [[validation|Excel book requirements]], default = true;
* captions - available column caption that would be used for mapping;

##See also
* [[Excel book requirements]]