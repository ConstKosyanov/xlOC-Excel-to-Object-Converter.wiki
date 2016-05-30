#Header
Row in xlsx file that contains caption declared by [[xlField]] attribute.
###Mapping algorithm
For each class properties that marked by [[xlFieldAttribute|xlField]] and is required, try to find match in row values. If match not exists, then property is added in missing fields list. If missing fields contains any objects, then row is invalid.