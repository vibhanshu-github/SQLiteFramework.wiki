# AutoIncrement

**Syntax:**
```cs
[AttributeUsage(AttributeTargets.Property)]
public class AutoIncrement: System.Attribute
```

**Description:**
When a property is marked with AutoIncrement Attribute, SQLiteFramework takes special precautions to ensure that, that property gets auto-incremented for every object that is being inserted in the table.
Properties marked with AutoIncrement must be of Numeric type i.e
* int
* byte
* short
* long

(both signed and unsigned)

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
        [AutoIncrement]
        public int ID { get; set; }

        [Field]
        public DateTime Dob { get; set; }

        //Since the Object are being created Using Reflection a Default Constructor in Required.
        public StudentModel() { }
    }

}
```