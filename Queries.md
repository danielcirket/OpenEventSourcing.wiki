Implementing queries using OpenEventSourcing is as simple as implementing the `IQuery<TResult>` interface:

```c#
public class RoomBookingQuery : IQuery<RoomBooking>
{    
    // <Your query properties>

    public RoomBookingQuery(/* ... */)
    {
        // ...
    }
}
```

```c#
public class RoomBooking : IQueryResult
{    
    // <Your result properties>
}
```

In order to dispatch the newly created query you firstly need to implement an accompanying `IQueryHandler<TQuery, TQueryResult>`:

```c#
public class RoomBookingQueryHandler : IQueryHandler<RoomBookingQuery, RoomBooking>
{
    public async Task<RoomBooking> RetrieveAsync(RoomBookingQuery query)
    {
        // <Your logic>
    }
}
```

With both a query and associated handler attached you will be able to send queries. Below is an example from an ASP.NET Core Api controller action:

```c#
[ApiController, ApiVersion("1.0"), Route("v{version:apiVersion}/[controller]")]
public class BookingController : Controller
{
    private readonly IQueryDispatcher _queryDispatcher;

    public BookingController(IQueryDispatcher queryDispatcher)
    {
        if (queryDispatcher == null)
            throw new ArgumentNullException(nameof(queryDispatcher));

        _queryDispatcher= queryDispatcher;
    }

    [HttpGet("{id}")]
    public async Task<RoomBooking> Get(Guid id)
    {
        var query = new BookingQuery(/* ... */);
        var result = await _queryDispatcher.RetrieveAsync(query);

        return result;
    }
}
```
