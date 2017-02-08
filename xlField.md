# XLOC.Utility.xlField
Atrttribute for map custome class on excel sheet.

##Constructor
`public xlFieldAttribute(xlContentType contentType, bool isRequired, params string[] captions)`
* [[contentType|xlContentType]] - cells type that would be used to write cell, default = shared string;
* isRequired - uses in sheet [[validating|Excel book requirements]], default = true;
* captions - available captions of column that would be used for mapping;

##See also
* [[Excel book requirements]]