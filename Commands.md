Implementing commands using OpenEventSourcing is as simple as either implementing the `ICommand` interface, or inheriting from the `Command` abstract class:

```c#
public class BookRoomCommand : ICommand
{
    public Guid Id { get; }
    public Guid AggregateId { get; }
    public Guid CorrelationId { get; }
    public DateTimeOffset Timestamp { get; }
    public int Version { get; }
    public string UserId { get; }
    
    // <Your command properties>

    public BookRoomCommand(/* ... */)
    {
        // ...
    }
}
```

or 

```c#
public class BookRoomCommand : Command
{
    // <Your command properties>

    public BookRoom(/* ... */)
    {
        // ...
    }
}
```

In order to dispatch the newly created command you firstly need to implement an accompanying `ICommandHandler<BookRoomCommand>`:

```c#
public class BookRoomCommandHandler : ICommandHandler<BookRoomCommand>
{
    public async Task HandleAsync(BookRoomCommand command)
    {
        // <Your logic>
    }
}
```

With both a command and associated handler attached you will be able to send commands. Below is an example from an ASP.NET Core Api controller action:

```c#
[ApiController, ApiVersion("1.0"), Route("v{version:apiVersion}/[controller]")]
public class BookingController : Controller
{
    private readonly ICommandDispatcher _commandDispatcher;

    public BookingController(ICommandDispatcher commandDispatcher)
    {
        if (commandDispatcher == null)
            throw new ArgumentNullException(nameof(commandDispatcher));

        _commandDispatcher = commandDispatcher;
    }

    [HttpPost]
    public async Task Post(BookRoomRequest request)
    {
        var command = new BookRoomCommand(/* ... */);
        await _commandDispatcher.DispatchAsync(command);
    }
}
```
