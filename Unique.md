# Unique

**Syntax:**
```cs
[AttributeUsage(AttributeTargets.Property)]
public class Unique : System.Attribute
```

**Description:**
When a property is marked with Unique Attribute, SQLiteFramework takes precaution to make sure that this property must be unique across all the object stored in the database's table.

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
        public int ID { get; set; }

        [Field]
        public DateTime Dob { get; set; }

        [Field]
        [Unique]
        public ulong PhoneNumber { get; set; }


        //Since the Object are being created Using Reflection a Default Constructor in Required.
        public StudentModel() { }
    }

}
```

**Important Note:**
Remember that a UNIQUE field could still be null.