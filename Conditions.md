# Conditions

**Syntax:**
```cs
public class Conditions
```

**Description:**

Conditions is the class used to pass query its its corresponding parameter between several classes and methods defined inside **SQLiteFramework**. No practical use whatsoever.

# Content of SQLiteModel class
* SQLiteModel
    * Fields
        * Params:Dictionary<string, string>
    * Properties
        * Condition:string
    * Mehods
        * Object Constructors
            * Conditions()

**Usage:**

```cs
//Definition on Condition Class
//No Direct use.
public class Conditions
        {
            public string Condition { get; set; } = "";
            public Dictionary<string, string> Params = null;
            public Conditions() { }
        }
```