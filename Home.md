**DapprWire** simplifies the integration of **Dapper** into **Microsoft's Dependency Injection (DI) container**, making database connectivity effortless and efficient. It provides an abstraction layer for **connection and transaction management**, that can be easily injected into your services or repositories, while exposing all Dapper operations so you can use it as your micro-ORM the same way you use **Dapper**.

If you're tired of manually wiring `IDbConnection` into Microsoft DI, reminding yourself to pass `IDbTransaction` as an argument, or simply have some logs to help analyzing production problems, **DapprWire** provides a clean and simple solution for that.

```cs
// container registration
var connectionString = builder.Configuration.GetConnectionString("ProductsDatabase");
builder.Services.AddDatabase(_ => new SqlConnection(connectionString), options =>
{
    options.DefaultTimeout = 5;
});
```

```cs
// usage inside your application
public class ProductsRepository(IDatabaseSession databaseSession)
{
    public async Task<Product> GetByIdAsync(long id, CancellationToken ct)
    {
        return await databaseSession.QuerySingleOrDefaultAsync<Product>(@"
select
    Id, Name, Price
from Products
where
    Id = @ProductId", new
        {
            ProductId = id
        }, ct);
    }

    public async Task<long> CreateAsync(string name, decimal price, CancellationToken ct)
    {
        return await databaseSession.ExecuteScalarAsync<long>(@"
insert into Products (
    Name, Price
)
values (
    @Name, @Price
);
select cast(SCOPE_IDENTITY() as bigint);", new
        {
            Name = name,
            Price = price
        }, ct);
    }
}
```

