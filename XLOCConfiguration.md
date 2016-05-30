#XLOC.XLOCConfiguration
Configuration class for reader. Include next properties:
* **EventHandler\<[[SheetValidationErrorEventArgs]]> ValidationFailureEvent** - calling on sheet missing some [[isRequired|xlField]] properties or there some exceptions on [[header|Header]] reading;
* **EventHandler\<[[CellReadingErrorEventArgs]]> CellReadingErrorEvent** - calling where there is some problems with cell convertion;
* **uint[] Sheets** - filltering sheets, if this parameter is not null, then will be converted only specified;
* **bool ContinueOnRowReadingError** - if true, then on CellReadingErrorEvent convertion process will be interrupted;
* **[[SkipModeEnum]] SkipMode** - declare skiping mode, default - None;
* **int? SkipCount** - declare skiped rows count, uses only in manual skip mode;
