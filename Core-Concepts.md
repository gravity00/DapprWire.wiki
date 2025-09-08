**DapprWire** main goal is to simplify the integration of **Dapper** into **Microsoft's Dependency Injection (DI) container**, helping the management of database connections and wiring up database transactions. Because of this, **DapprWire** is implemented in a more object oriented approach to access SQL databases instead of using extension methods like **Dapper**, offering a wide range of classes that can be depended on.

# `IDatabase` / `IDatabase<TName>`

These interfaces represent a database and are intended to be used by the application to open new sessions on demand, conceptually working as a factory for `IDatabaseSession` instances. Keep in mind that every time a database session is created it will internally hold a new `DbConnection` so don't forget to dispose the session when you don't need it anymore.

```cs
public async Task ExampleAsync(IDatabase database, CancellationToken ct)
{
    // this creates a new database connection
    await using (var databaseSession = await database.ConnectAsync(ct))
    {
        await databaseSession.QuerySingleAsync<int>("select 1", ct);
    }

    // this creates another database connection
    await using (var databaseSession = await database.ConnectAsync(ct))
    {
        await databaseSession.QuerySingleAsync<int>("select 1", ct);
    }
}
```

The default **DapprWire** implementation is completely thread-safe so instances of `IDatabase` or `IDatabase<TName>` can be safely shared and used as a singleton across all the application. This is actually the `ServiceLifetime` chosen when they are registered into the `IServiceCollection` when using the provided `AddDatabase*` extension methods:

```cs
services.AddSingleton<IDatabase<TName>, Database<TName>>();
```