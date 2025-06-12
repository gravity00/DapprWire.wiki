To start using **DapprWire** you will need to add a reference to its binaries in your project. The simplest way to do this is to use either the NuGet package manager or the dotnet CLI to add a reference to the NuGet packages:

| Package | NuGet | Downloads | Purposes |
| ------- | ----- | --------- | -------- |
| [DapprWire.Contracts](https://www.nuget.org/packages/DapprWire.Contracts) | [![DapprWire.Contracts](https://img.shields.io/nuget/v/DapprWire.Contracts.svg)](https://www.nuget.org/packages/DapprWire.Contracts) | [![DapprWire.Contracts](https://img.shields.io/nuget/dt/DapprWire.Contracts.svg)](https://www.nuget.org/packages/DapprWire.Contracts) | Contains contracts like `IDatabase`, `IDatabaseSession`, `IDatabaseTransaction` or `SqlOptions` |
| [DapprWire](https://www.nuget.org/packages/DapprWire) | [![DapprWire](https://img.shields.io/nuget/v/DapprWire.svg)](https://www.nuget.org/packages/DapprWire) | [![DapprWire](https://img.shields.io/nuget/dt/DapprWire.svg)](https://www.nuget.org/packages/DapprWire) | Contains core implementation like `Database`, `DatabaseSession` or `DatabaseTransaction` |
| [DapprWire.MicrosoftExtensions](https://www.nuget.org/packages/DapprWire.MicrosoftExtensions) | [![DapprWire.MicrosoftExtensions](https://img.shields.io/nuget/v/DapprWire.MicrosoftExtensions.svg)](https://www.nuget.org/packages/DapprWire.MicrosoftExtensions) | [![DapprWire.MicrosoftExtensions](https://img.shields.io/nuget/dt/DapprWire.MicrosoftExtensions.svg)](https://www.nuget.org/packages/DapprWire.MicrosoftExtensions) | Extensibility for `Microsoft.Extension.*` for container registration and logging |

# Installation

Using the NuGet package manager console within Visual Studio run the following command:

```sh
Install-Package DapprWire
```

Or using the .NET CLI from a terminal window:

```sh
dotnet add package DapprWire
```