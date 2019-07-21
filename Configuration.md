Within the `ConfigureServices` method of `Startup.cs` ([WebHost](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/web-host) e.g. ASP.NET Core) or `ConfigureServices` on the `HostBuilder` when using the [generic host](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host):

```c#
public void ConfigureServices(IServiceCollection services)
{
    services.AddOpenEventSourcing()
            .AddEntityFrameworkCoreSqlServer()
            .AddCommands()
            .AddEvents()
            .AddQueries()
            .AddJsonSerializers();
}
```

### Adding Commands

```c#
public static IOpenEventSourcingBuilder AddCommands(this IOpenEventSourcingBuilder builder);
```

Adding events will register all `ICommandHandler<T>` implementations that can be found. They are discovered via an assembly scan, using `Scrutor` and registered as scoped services via their interface(s). 

In addition to discovering and registering all `ICommandHandler<T>` implementations, `ICommandDispatcher` implementations will also be registered via their interface(s). Typically we'd expect you to only use one dispatcher, but we will register all that are discovered, allowing consumers flexibility. By default we supply a default command dispatcher implementation `CommandDispatcher`.

### Adding Events

```c#
public static IOpenEventSourcingBuilder AddEvents(this IOpenEventSourcingBuilder builder);
```

Adding events will register all `IEventHandler<T>` implementations that can be found. They are discovered via an assembly scan, using `Scrutor` and registered as scoped services via their interface(s). 

In addition to discovering and registering all `IEventHandler<T>` implementations, `IEventDispatcher` implementations will also be registered via their interface(s). Typically we'd expect you to only use one dispatcher, but we will register all that are discovered, allowing consumers flexibility. By default we supply a default event dispatcher implementation `EventDispatcher`.

### Adding Queries

```c#
public static IOpenEventSourcingBuilder AddQueries(this IOpenEventSourcingBuilder builder);
```

Adding commands will register all `IQueryHandler<TQuery, TResult>` implementations that can be found. They are discovered via an assembly scan, using `Scrutor` and registered as scoped services via their interface(s). 

In addition to discovering and registering all `IQueryHandler<TQuery, TResult>` implementations, `IQueryDispatcher` implementations will also be registered via their interface(s). Typically we'd expect you to only use one dispatcher, but we will register all that are discovered, allowing consumers flexibility. By default we supply a default query dispatcher implementation `QueryDispatcher`.

### Adding projections

In progress.

### Adding Serializers

```c#
public static IOpenEventSourcingBuilder AddJsonSerializers(this IOpenEventSourcingBuilder builder);
```

By default no assumption is made about which serialization format you are using, so one of the serialization packages needs to be added.

### Adding a database provider

```c#
public static IOpenEventSourcingBuilder AddEntityFrameworkCoreSqlServer(this IOpenEventSourcingBuilder builder, Action<SqlServerDbContextOptionsBuilder> optionsAction = null);
```

In order to use some of the features provided by OpenEventSourcing you will also need to install a accompanying database provider package.

The database provider package supplies implementations for the various stores available: `ICommandStore`, `IEventStore` and `IQueryStore` and also the `IProjectionWriter<TView>`.

The current packages are all based on using EntityFrameworkCore, however you can implement your own provider and implementations if that's desired.

### Adding a message bus

```c#
public static IOpenEventSourcingBuilder AddAzureServiceBus(this IOpenEventSourcingBuilder builder, Action<ServiceBusOptions> optionsAction)
```

Adding a message bus will register the appropriate services and implementation of `IEventBus` in order to send and receive messages through the selected provider. No default provider is registered.

```c#
public void ConfigureServices(IServiceCollection services)
{
    services.AddOpenEventSourcing()
            .AddAzureServiceBus(options => {
                options.UseConnection(/* ... */);
                options.AddSubscription(subscription =>
                {
                    subscription.UseName(/* ... */);
                    subscription.ForEvent<MyEvent>();
                    subscription.ForEvent<MyOtherEvent>();
                });
                options.AddSubscription(subscription =>
                {
                    subscription.UseName(/* ... */);
                    subscription.ForEvent<OtherEvent>();
                });
            });
}
```









