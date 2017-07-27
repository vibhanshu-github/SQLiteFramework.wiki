Welcome to the SQLiteFramework wiki!

using SQLiteFramework;

namespace SQLiteFrameworkDemo
{
    class StudentModel : SQLiteModel
    {
        [Field]
        [PrimaryKey, AutoIncrement]
        public ulong ID { get; set; }

        [Field]
        [NotNull]
        public string Name { get; set; } = "Unknown";// A NotNull Attributed Property can't be null else SQLiteException will be thrown. 

        [Field]
        [Default(true)]
        public bool Gender { get; set; }

        [Field]
        public int Age { get; set; }

        [Field]
        [Unique]
        public ulong PhoneNumber { get; set; }

        //Since the Oject are being created Using Reflection a Default Constructor in Required.
        public StudentModel() { }
    }
}
