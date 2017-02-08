#XLOC.XLOCConfiguration
Configuration class for reader. Include next properties:
* **EventHandler\<[[SheetValidationErrorEventArgs]]> ValidationFailureEvent** - called when sheet is misses some [[isRequired|xlField]] properties or there is some [[header|Header]] reading exceptions;
* **EventHandler\<[[CellReadingErrorEventArgs]]> CellReadingErrorEvent** - called when there is some problems with cell conversion;
* **uint[] Sheets** - the filter of sheets, if this parameter is not null, then will be converted only specified;
* **bool ContinueOnRowReadingError** - interrupts conversion in case of reading error;
* **[[SkipModeEnum]] SkipMode** - declares a mode of skipping, default - None;
* **int? SkipCount** - declares the number of rows to skip, used only in the manual skip mode;
* **bool AutoDispose** - _to write_