**DapprWire** main goal is to simplify the integration of **Dapper** into **Microsoft's Dependency Injection (DI) container**, helping the management of database connections and wiring up database transactions. Because of this, **DapprWire** is implemented in a more object oriented approach to access SQL databases instead of using extension methods like **Dapper**, offering a wide range of classes that can be depended on.

# `IDatabase`

This interface represents a database and is used by the application to open new sessions on demand, conceptually working as a factory for `IDatabaseSession` instances. Keep in mind that every time a database session is created it will internally hold a new `DbConnection` so don't forget to dispose the session when you don't need it anymore.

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
services.AddSingleton<IDatabase, Database<DefaultDatabaseName>>();
```

## `IDatabase<TName>`

This is a specialised `IDatabase` interface that is used to strongly-type a given database, useful when the application connects to multiple databases so you need to be able to resolve each database instance individually. The `TName` must be a type implementing `IDatabaseName`.

```cs
public sealed class ProductsDatabase : IDatabaseName { }

public sealed class ClientsDatabase : IDatabaseName { }

public class AggregationService(
    IDatabase<ProductsDatabase> productsDatabase,
    IDatabase<ClientsDatabase> clientsDatabase
)
{
    public async Task DoStuffAsync(CancellationToken ct)
    {
        await using var productsDatabaseSession = await productsDatabase.ConnectAsync(ct);
        await using var clientsDatabaseSession = await clientsDatabase.ConnectAsync(ct);

        // ...
    }
}
```

# `IDatabaseSession`