Implementing events using OpenEventSourcing is as simple as either implementing the `IEvent` interface, or inheriting from the `Event` abstract class:

```c#
public class RoomBooked : IEvent
{
    public Guid Id { get; }
    public Guid AggregateId { get; }
    public Guid? CorrelationId { get; }
    public Guid? CausationId { get; }
    public DateTimeOffset Timestamp { get; }
    public int Version { get; }
    public string UserId { get; }
    
    // <Your event properties>

    public RoomBooked(/* ... */)
    {
        // ...
    }
}
```

or 

```c#
public class RoomBooked : Event
{
    // <Your event properties>

    public RoomBooked(/* ... */)
    {
        // ...
    }
}
```

Depending on your application requirements, you may be dispatching them to a message bus, then receiving the event to do further work asynchronously. In order to dispatch the newly created event you firstly need to implement an accompanying `IEventHandler<TEvent>`:

```c#
public class RoomBookedEventHandler : IEventHandler<RoomBooked>
{
    public async Task HandleAsync(RoomBooked @event)
    {
        // <Your logic>
    }
}
```

With both a event and associated handler attached you will be able to dispatch events, typically when received via a message bus/broker/queue:

```c#
private async Task OnEventReceived(IEvent @event)
{
    await _eventDispatcher.DispatchAsync(@event);
}
```

