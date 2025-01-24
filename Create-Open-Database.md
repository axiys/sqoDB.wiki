# Create/Open Database
SqoDB stores its data in a file called "data.mdb" within a specified folder on disk. As a best practice we recommend opening a database only once and then using that database instance throughout your application runtime. The examples below show factory classes that create and open SqoDB database instances for each platform supported.

### Custom Folder Name
You may customize the folder name for your database storage file by passing the folder name into the main SqoDB constructor. The SqoDBFactory example shows how to customize this path.

### SqoDBFactory: Full Example
Note: The SqoDBFactory class is now included in SqoDB directly as of version 5.5.0.10.
```
class SqoDBFactory
{
    public static string siaoqodbPath;
    private static SqoDB instance;
    ///<summary>
    /// Set the path where the database file will reside
    ///</summary>
    public static void SetPath(string path)
    {
        siaoqodbPath = path;
    }
    ///<summary>
    /// Acquire an instance of the database engine
    ///</summary>
    public static SqoDB GetInstance()
    {
        if (instance == null)
        {
            instance = new SqoDB(siaoqodbPath);
        }
        return instance;
    }
    ///<summary>
    /// Close the database
    ///</summary>
    public static void CloseDatabase()
    {
        if (instance != null)
        {
            instance.Close();
            instance = null;
        }
    }
}
```
For your reference, here is a SqoDBFactory class that was created by a customer; this class supports multiple named instances of SqoDB and is useful if you need more than one database in your application.
```
using System;
using Sqo;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
[assembly: Dependency(typeof(SqoDBFactory))]
namespace SiaqoTasky.iOS
{
    public class SqoDBFactory : ISiaqo
    {
        /// 
        /// The siaqod database variables stord in a dictionary to save time and hopefully memory
        /// 
        private static readonly Dictionary SiaqoDatabases = new Dictionary();
        #region Database management code
        /// 
        /// Gets the database instance or creates one
        /// 
        /// The instance.
        /// Database.
        public ISqoDB GetInstance(string database)
        {
            try
            {
                //Does it exist in the dictionary...
                SqoDB db;
                if (SiaqoDatabases != null)
                {
                    if (SiaqoDatabases.TryGetValue(database, out db)) return db;
                }
                //Did not find it so add it...
                var dbpath = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Personal), database);
                var config = new Configurator();
				SqoDBConfigurator.ApplyConfigurator(config);
                db = new SqoDB(dbpath);
                //Add the instance to the list
                SiaqoDatabases?.Add(database, db);
                return db;
            }
            catch (Exception ex)
            {
                if (Debugger.IsAttached)
                {
                    Debug.WriteLine(ex.Message);
                }
                return null;
            }
        }
        public bool CloseInstance(string database = "DEFAULTDB")
        {
            try
            {
                SqoDB db;
                if (SiaqoDatabases != null)
                {
                    if (SiaqoDatabases.TryGetValue(database, out db))
                    {
                        db.Close();
                        return SiaqoDatabases.Remove(database);
                    }
                    //Nothing to do 
                    return true;
                }
                //Nothing to do
                return true;
            }
            catch (Exception ex)
            {
                if (Debugger.IsAttached)
                {
                    Debug.WriteLine(ex.Message);
                }
                return false;
            }
        }
        public void Shutdown()
        {
            try
            {
                if (SiaqoDatabases != null)
                {
                    foreach (var database in SiaqoDatabases)
                    {
                        database.Value.Close();
                    }
                }
            }
            catch (Exception ex)
            {
                if (Debugger.IsAttached)
                {
                    Debug.WriteLine(ex.Message);
                }
            }
        }
        #endregion
    
    }
}
```
.NET
```
SqoDBFactory.SetPath("D:\databases\sdb");
var sqo = SqoDBFactory.GetInstance();
```
SqoDBFactory: WindowsStore OR WindowsPhone
```
SqoDBFactory.SetPath(Windows.Storage.ApplicationData.Current.LocalFolder.Path);
var sqo = SqoDBFactory.GetInstance();
```
SqoDBFactory: Xamarin.iOS
```
SqoDBFactory.SetPath(Environment.GetFolderPath(Environment.SpecialFolder.Personal));
var sqo = SqoDBFactory.GetInstance();
```
SqoDBFactory: Xamarin.Android
```
SqoDBFactory.SetPath(Environment.GetFolderPath(Environment.SpecialFolder.Personal));
var sqo = SqoDBFactory.GetInstance();
```
Using the SqoDBFactory Instance
Now that we have a static instance, let's create, update and delete an object in the SqoDB database:
```
SqoDBFactory.SetPath("D:\databases\sdb");
var sqodb = SqoDBFactory.GetInstance();
Employee employee = new Employee();
employee.FirstName = "John";
employee.LastName = "Walter";
employee.Age = 31;
employee.HireDate = new DateTime(2008, 10, 12);
//insert will occur
sqodb.StoreObject(employee);
employee.Age = 32;
//update will occur
sqodb.StoreObject(employee);
//delete will occur
sqodb.Delete(employee);
```
Custom Database Size and Type Limits
You may specify the maximum size and types to be stored in your database when it is constructed. The following example will construct a database with a maximum size of 100MB and a maximum of 50 different object types allowed (100/2).
Note, if you do not specify anything here, the database will have a maximum size of 50MB and will be able to contain 25 different types.
```
SqoDB sqo = new SqoDB(objPath, 100 * 1024 * 1024, 100)
```