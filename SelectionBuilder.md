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
          ## Relation Operations
            * IsCaseEqualsTo(string val):SelectionBuilder
            * IsCaseNotEqualsTo(string val):SelectionBuilder
            * IsEqualsTo(string val):SelectionBuilder
            * IsNotEqualsTo(string val):SelectionBuilder
            * IsLessThan(string val):SelectionBuilder
            * IsLessThanEqualsTo(string val):SelectionBuilder
            * IsGreaterThan(string val):SelectionBuilder
            * IsGreaterThanEqualsTo(string val):SelectionBuilder
          ## Logical Operations
            * Where(string key):SelectionBuilder
            * And(string key):SelectionBuilder
            * Or(string key):SelectionBuilder
            * Not(string val = null):SelectionBuilder
            * Like(string val):SelectionBuilder
            * Glob(string val):SelectionBuilder
            * Between(int start, int end):SelectionBuilder
            * Exists(string subQuery):SelectionBuilder
            * In(string val):SelectionBuilder
            * Limit(int value):SelectionBuilder
          ## Other Operations
            * OrderBy(string param, bool desc = false):SelectionBuilder
            * GroupBy(string key):SelectionBuilder
            * Having(string condition):SelectionBuilder
          ## Parameter Binding Operations
            * SetParams(Dictionary<string, string> Params):SelectionBuilder
            * AddParams(string key, string val):SelectionBuilder
          ## Building the Selection Query.
            * Build():Conditions
        * Object Constructors
            * SelectionBuilder(string key)
            * SelectionBuilder()

**Usage:**

```cs
    public class StudentModel : SQLiteModel
    {
        [Field]
        [PrimaryKey, AutoIncrement]
        public new ulong ID { get; set; }

        [Field]
        public string Name { get; set; }

        public StudentModel()
        {
            this.Name = "someone";
        }
    }
    public class MainProgram
    {
        public static void Main()
        {
            StudentModel.UseDatabase("Demo");
            StudentModel obj = StudentModel.NewInstance<StudentModel>();
            StudentModel.Insert(obj);
            List<StudentModel> List = StudentModel.Select<StudentModel>(new SelectionBuilder()
                .Where("name")
                .IsEqualsTo("someone")
                .Build());
            foreach (StudentModel sm in List)
            {
                Console.WriteLine(sm.ID+"|"+sm.Name);
            }
        }
    }
```