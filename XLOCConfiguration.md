#XLOC.XLOCConfiguration
Configuration class for reader. Include next properties:
* **EventHandler\<[[SheetValidationErrorEventArgs]]> ValidationFailureEvent** - called when sheet is misses some [[isRequired|xlField]] properties or there is some [[header|Header]] reading exceptions;
* **EventHandler\<[[CellReadingErrorEventArgs]]> CellReadingErrorEvent** - called when there is some problems with cell conversion;
* **uint[] Sheets** - a sheets filter, if this parameter is not null, then will be converted only specified;
* **bool ContinueOnRowReadingError** - interut conversion in case of reading error. if it's true then CellReadingError event conversion process will be interrupted;
* **[[SkipModeEnum]] SkipMode** - declare skipping mode, default - None;
* **int? SkipCount** - declare number of rows skiped, used only in manual skip mode;
