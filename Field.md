# Default

**Syntax:**
```cs
[AttributeUsage(AttributeTargets.Property)]
public class Default : System.Attribute
```

**Description:**
When a property is marked with Default Attribute, a default value gets associated with that property regardless its initial values provided by C#. So you can insert objects without setting those property which are marked with Default and a default value is provided.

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

        //Since the Object are being created Using Reflection a Default Constructor in Required.
        public StudentModel() { }
    }

}
```