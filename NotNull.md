# NotNull

**Syntax:**
```cs
[AttributeUsage(AttributeTargets.Property)]
public class NotNull : System.Attribute
```

**Description:**
When a property is marked with NotNull Attribute, SQLiteFramework will only insert/update that object if that property does not contain null value.
Remember that in C# all reference type has null as its default value, so make sure to initialize it either in a constructor or dynamically before insert/update operation.

**Usage:**

```cs
    public class StudentModel : SQLiteModel
    {
        /* Some Field goes here
        ...
        ...
        ...
        */

        [Field]
        [NotNull]
        public int ID { get; set; }

        [Field]
        public DateTime Dob { get; set; }

        //Since the Object are being created Using Reflection a Default Constructor in Required.
        public StudentModel() { }
    }

}
```

**Important Note:**
Remember that Nullable value types(like int, float, double etc) have null as its default value.