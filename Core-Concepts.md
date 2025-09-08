**DapprWire** main goal is to simplify the integration of **Dapper** into **Microsoft's Dependency Injection (DI) container**, helping the management of database connections and wiring up database transactions. Because of this, **DapprWire** is implemented in a more object oriented approach to access SQL databases instead of using extension methods like **Dapper**, offering a wide range of classes that can be depended on.

# `IDatabase` / `IDatabase<TName>`

These interfaces represent a given database that 