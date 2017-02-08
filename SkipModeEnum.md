#XLOC.Utility.SkipModeEnum
Enum type for configure mode of skipping
###Values
* [0] **None** - rows will not be skipped, convertion will begin from first row;
* [1] **Manual** - will skip some number of rows, declared in SkipCount property of the configuration;
* [2] **Auto** - [[The mapping of header|Header#Mapping]] will begin from first row and will go through the every, until would be found first valid row. This case may take a lot of time, especially for wide tables.