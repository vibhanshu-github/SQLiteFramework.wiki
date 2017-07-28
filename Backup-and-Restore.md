SQLiteFramework Provides you with the ability to take backup of your database to a file and restore a backup file to the database.
The **SQLiteModel** contains two method for this purpose:-

# Backup(string file)
Takes a backup of the currently selected database to the given file. If the file already exists, it gets overwritten.

# Restore(string file)
Before Restore Could be called the current Database Connection Must be dropped via **Dispose()** method call.
You can check the current connection status using **IsDisposed** Property.
Restores the file's content to the selected Database. The Database currently selected is overwritten.
To prevent data loss from the current Database Switch the currently selected Database by calling:
UseDatabase(string DBName).

# UseDatabase(string DBName)
Switch's the currently selected database to the given database. If the given database does not Exists, It'll create a new one With the same name that is passed as parameter.

## Note:

**UseDatabase(string):void** must be called before any other database operation method is called. This method sets the Database that is to be used for all further operation.