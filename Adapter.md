# SQLiteModel.Adapter

**Syntax:**
```cs
protected class Adapter
```

**Description:**
You can create you own custom Model skeleton for a different kind of database using SQLiteFramework's source code.
The Adapter class's job is to provide a means of communicating with the Database, weather it's embedded, Locally hosted, or remote.
If you want to Create a connection with a different database then sqlite you can Extend the Adapter class and do so.

# Content of SQLiteModel class
* SQLiteModel
    * Fields
        * _Database:string
    * Properties
        * IsDisposed:bool
    * Mehods
        * Non-Static
            * SetConnection():void
            * ExecuteQuery(string txtQuery):int
            * ExecuteMultipleQuery(List<string> QueryList, List<Dictionary<string, string>> ParamsList = null):int
            * ExecuteDataQuery(string query, Dictionary<string, string> Params = null):DataSet
            * Dispose():void
        * Object Constructors
            * Adapter()

**Usage:**

```cs
private static Adapter Adap = new Adapter();
```