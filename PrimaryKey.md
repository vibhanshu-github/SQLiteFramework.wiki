# PrimaryKey

**Syntax:**
```cs
[AttributeUsage(AttributeTargets.Property)]
public class PrimaryKey : System.Attribute
```

**Description:**
When a property is marked with PrimaryKey Attribute, SQLiteFramework take precaution to make sure that, that particular field's value must be **UNIQUE and NOT NULL**. So that every object can be uniquely identified.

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
        [PrimaryKey]
        public int ID { get; set; }

        [Field]
        public DateTime Dob { get; set; }

        //Since the Object are being created Using Reflection a Default Constructor in Required.
        public StudentModel() { }
    }

}
```

**Important Note:** 
If a class is extended with SQLiteModel class, the SQLiteModel class automatically declares an 
```cs
public ulong ID { get; set; } 
``` 
property for you. But you can add your own implementation of ID if you want.
Example:

```cs
class StudentModel : SQLiteModel
{
    /*  
        ...
    */
    [Field]
    [PrimaryKey, AutoIncrement]
    public new ulong ID { get; set; }

    /*  some other stuff
        ...
    */
    public StudentModel() { }
}
```