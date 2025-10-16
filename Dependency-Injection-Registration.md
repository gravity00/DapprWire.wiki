To simplify the registration into **Microsoft's Dependency Injection (DI)** container, **DapprWire** provides some extension methods for the `IServiceCollection` interface to add all the required services to connect to a single or multiple databases.

# Single Database

Use the method `AddDatabase` if the application only connects to a single database. It receives a builder function for `DbConnection` with access to the `IServiceProvider` (if some services are required to initialise the connection) and, optionally, a configuration callback for `DatabaseOptions`.