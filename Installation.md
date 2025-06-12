To start using **DapprWire** you will need to add a reference to its binaries in your project. The simplest way to do this is to use either the NuGet package manager or the dotnet CLI to add a reference to the NuGet packages:

| Package | NuGet | Downloads | Purposes |
| ------- | ----- | --------- | -------- |
| [DapprWire.Contracts](https://www.nuget.org/packages/DapprWire.Contracts) | [![DapprWire.Contracts](https://img.shields.io/nuget/v/DapprWire.Contracts.svg)](https://www.nuget.org/packages/DapprWire.Contracts) | [![DapprWire.Contracts](https://img.shields.io/nuget/dt/DapprWire.Contracts.svg)](https://www.nuget.org/packages/DapprWire.Contracts) | Contains contracts like `IDatabase`, `IDatabaseSession`, `IDatabaseTransaction` or `SqlOptions` |
| [DapprWire](https://www.nuget.org/packages/DapprWire) | [![DapprWire](https://img.shields.io/nuget/v/DapprWire.svg)](https://www.nuget.org/packages/DapprWire) | [![DapprWire](https://img.shields.io/nuget/dt/DapprWire.svg)](https://www.nuget.org/packages/DapprWire) | Contains core implementation like `Database`, `DatabaseSession` or `DatabaseTransaction` |
| [DapprWire.MicrosoftExtensions](https://www.nuget.org/packages/DapprWire.MicrosoftExtensions) | [![DapprWire.MicrosoftExtensions](https://img.shields.io/nuget/v/DapprWire.MicrosoftExtensions.svg)](https://www.nuget.org/packages/DapprWire.MicrosoftExtensions) | [![DapprWire.MicrosoftExtensions](https://img.shields.io/nuget/dt/DapprWire.MicrosoftExtensions.svg)](https://www.nuget.org/packages/DapprWire.MicrosoftExtensions) | Extensibility for `Microsoft.Extension.*` for container registration and logging |

Using the NuGet package manager console within Visual Studio run the following command:

```sh
Install-Package DapprWire
```

Or using the .NET CLI from a terminal window:

```sh
dotnet add package DapprWire
```

You can now create a `Database` instance and to connect and query your data using a `IDatabaseSession` which exposes all methods you could use with **Dapper**.

```cs
var database = new Database(new DatabaseOptions
{
    DefaultTimeout = 5
}, () => new SqlConnection(connectionString));

await using var databaseSession = await database.ConnectAsync(ct);

var products = await databaseSession.QueryAsync<Product>(
    "select * from products",
    ct
);
```

# Microsoft Hosting

When using the `Microsoft.Extensions.Hosting` package you simply add a reference to the `DapprWire.MicrosoftExtensions` package and use the `AddDatabase` method to register all services into the container.

Using the NuGet package manager console within Visual Studio run the following command:

```sh
Install-Package DapprWire.MicrosoftExtensions
```

Or using the .NET CLI from a terminal window:

```sh
dotnet add package DapprWire.MicrosoftExtensions
```

Now, using the `AddDatabase` method, you register all **DapprWire** services by passing a `DbConnection` factory and an optional configuration callback.

```cs
var builder = Host.CreateApplicationBuilder(args);

var connectionString = builder.Configuration.GetConnectionString("ProductsDatabase");

builder.Services.AddDatabase(_ => new SqlConnection(connectionString), options =>
{
    options.DefaultTimeout = 5;
});
```

After building the `host` you can now resolve the `IDatabase` singleton or scoped instances of `IDatabaseSession`.

```cs
using var host = builder.Build();

var database = host.Services.GetRequiredService<IDatabase>();

await using var databaseSession = await database.ConnectAsync(ct);

var products = await databaseSession.QueryAsync<Product>(
    "select * from products",
    ct
);
```