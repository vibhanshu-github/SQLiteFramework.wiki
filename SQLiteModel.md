# SQLiteModel

**Syntax:**
```cs
public class SQLiteModel
```

**Description:**
SQLiteModel is the base class for every other model that you want to create in you application. It contains all required skeleton code for your model to become a full blown SQLite table with ease.

SQLiteModel class contains all the required methods and properties that you require in a generic model, so that you can quickly start creating your own data-models.

# Content of SQLiteModel class
* SQLiteModel
    * Fields
        * ID:ulong
    * Properties
        * IsDisposed:bool
    * Methods
        * Non-Static
            * Update():bool
            * Delete():bool
        * Static
            * UseDatabase(string database):void
            * Insert(object This, bool CreateNew = false):bool
            * All<T>():List<T>
            * Select<T>(Conditions Condition = null):List<T>
            * UpdateMultiple<T>(List<T> ObjectList):bool
            * Backup(string toFile):bool
            * Restore(string fromFile):bool
            * Dispose():void
        * Object Constructors
            * NewInstance<T>():T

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