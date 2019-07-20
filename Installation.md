## Installation

### Base package

via package manager

```
Install-Package OpenEventSourcing
```

or via .NET CLI

```
dotnet add package OpenEventSourcing
```

---

### Serializers


By default no assumption is made about which serialization format you are using, so one of the serialization packages needs to be installed.

The current supported formats are:

- OpenEventSourcing.Serialization.Json

via package manager

```
Install-Package OpenEventSourcing.Serialization.Json
```

or via .NET CLI

```
dotnet add package OpenEventSourcing.Serialization.Json
```

---
### Database provider

In order to use some of the features provided by OpenEventSourcing you will also need to install a accompanying database provider package.

The current supported providers are:

- OpenEventSourcing.EntityFrameworkCore.SqlServer
- OpenEventSourcing.EntityFrameworkCore.Postgres
- OpenEventSourcing.EntityFrameworkCore.Sqlite
- OpenEventSourcing.EntityFrameworkCore.InMemory (For testing only)

via package manager

```
Install-Package OpenEventSourcing.EntityFrameworkCore.SqlServer
```

or via .NET CLI

```
dotnet add package OpenEventSourcing.EntityFrameworkCore.SqlServer
```

---

### Message bus provider

In order to use the message/event bus functionality you will need to install a message bus provider package.

The current supported providers are:

- OpenEventSourcing.Azure.ServiceBus

via package manager

```
Install-Package OpenEventSourcing.Azure.ServiceBus
```

or via .NET CLI

```
dotnet add package OpenEventSourcing.Azure.ServiceBus
```
