# How Objects are Stored
SqoDB stores objects in a special binary format (objects are not simply serialized). Additional metadata describing each object type is also stored. This enables the SqoDB engine to perform CRUD operations even without objects being instantiated. An example of this is the SqoDBManager that allows the user to manage database objects without having to create them at runtime.

Metadata describing object types enables SqoDB to greatly optimize queries. For example if you want to load objects with specified values for a particular field, the SqoDB engine will initially only load that field. Only when values match the desired criteria will objects be instantiated and returned.

SqoDB stores pointers to nested objects. Nested objects are, in turn, stored separately in the SqoDB database. Using pointers enables SqoDB to support both partial and eager object loading.

By default, SqoDB stores all private, internal, protected, public and static fields. If you want to ignore a field you can either use the Sqo.Attributes.Ignore attribute or call the SqoDBConfigurator.AddIgnore(…) method.
```
public class Person
{
    public int OID{get;set;}
    public string Name { get; set; }
    public int Age { get; set; }

    [Sqo.Attributes.Ignore]
    public int Ignored { get; set; }

    public Person()
    {
    }
}
```

Also note that each of your stored classes will need an empty constructor so that the engine can reconstruct your data.