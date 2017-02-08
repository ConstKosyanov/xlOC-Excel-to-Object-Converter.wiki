#Header
Row in xlsx file that contains caption declared by [[xlField]] attribute.
###Mapping algorithm
For each class's property which marked by [[xlFieldAttribute|xlField]] with `isRequired` parameter, tries to find match in the values of cells of row. If match wasn't found, then property is added in the list of missed fields.