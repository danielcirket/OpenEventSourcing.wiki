By default no assumption is made about which serialization format you are using, so one of the serialization packages needs to be installed.

Implementing your own serializer(s) is as simple as implementing one or more of the `ICommandDeserializer`, `ICommandSerializer`, `IEventDeserializer`, `IEventSerializer`, `IQueryDeserializer` or `IQuerySerializer` interfaces.

For an example, see the `OpenEventSourcing.Serialization.Json` package.

```c#
public interface ICommandDeserializer
{
    object Deserialize(string data, Type type);
    T Deserialize<T>(string data);
}
```

```c#
public interface ICommandSerializer
{
    string Serialize<T>(T data);
}
```

```c#
public interface IEventDeserializer
{
    object Deserialize(string data, Type type);
    T Deserialize<T>(string data);
}
```

```c#
public interface IEventSerializer
{
    string Serialize<T>(T data);
}
```
```c#
public interface IQueryDeserializer
{
    object Deserialize(string data, Type type);
    T Deserialize<T>(string data);
}
```

```c#
public interface IQuerySerializer
{
    string Serialize<T>(T data);
}
```


