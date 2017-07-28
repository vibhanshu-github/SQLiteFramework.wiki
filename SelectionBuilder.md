# SQLiteModel.SelectionBuilder

**Syntax:**
```cs
public class SelectionBuilder
```

**Description:**
SelectionBuilder is the class used to generated advance selection conditions.

# Content of SQLiteModel class
* SQLiteModel
    * Fields
        * Condition
    * Properties
        * Condition
    * Mehods
        * Non-Static
            * IsEqualsTo(string val):SelectionBuilder
            * Delete()
        * Object Constructors
            * SelectionBuilder(string key)
            * SelectionBuilder()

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
```