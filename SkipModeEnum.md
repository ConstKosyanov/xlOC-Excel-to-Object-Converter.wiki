#XLOC.Utility.SkipModeEnum
Enum type for configre skiping mode
###Values
* [0] **None** - rows will not skiped, converstion will begin from first row(header mapping);
* [1] **Manual** - skiped <SkipCount> rows;
* [2] **Auto** - [[header mapping|Header#Mapping]] will begin from first row. If it ivalid, then will try to map on next row, and so on until the end of table;