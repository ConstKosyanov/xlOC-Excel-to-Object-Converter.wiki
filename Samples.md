# Samples
### Declaring class
Sample from unti test project

    public class TestExcelClass : IxlCompatible
    {
        [xlField(xlContentType.Integer, "Field 1")]
        public int intProperty1 { get; set; }
        [xlField(xlContentType.Integer, false, "field 2")]
        public int? intProperty2 { get; set; }
        [xlField(xlContentType.Integer, false, "field 3")]
        public int? intProperty3 { get; set; }
        [xlField(xlContentType.Double, "fraction")]
        public decimal decimalProperty { get; set; }
        [xlField(xlContentType.Date, "Some date")]
        public DateTime SomeDate { get; set; }
        [xlField(xlContentType.SharedString, false, "Some string")]
        public string SomeString { get; set; }
        [xlField(xlContentType.SharedString, "Multicaption1", "Multicaption2")]
        public string MultiCaption { get; set; }
        [xlField(xlContentType.SharedString, false, "GuidField")]
        public Guid Guid { get; set; }
    }

In this case there is 4 required fields:

1. intProperty1
1. decimalProperty
1. SomeDate
1. MultiCaption

#### Reading
If one of them are missed, then validation will be failured. Other field will be filled from file if there are exists, or null or default values.

#### Writing
[[isRequeired|xlField]] uses only in read operation. Writing operation include all marked properties and there is no way(for now) to round that.

#### Multicapton
This field will be mapped on column titled any of string "Multicaption1", "Multicaption2" or property name(MultiCaption).
