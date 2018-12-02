Here is a comparison chart for the data size comparisons of different libraries compared to AnySerializer.

Test object:
```csharp
var person = new Person {
  Id = 12345,
  Name = "Fred",
  Address = new Address {
    Line1 = "Flat 1",
    Line2 = "The Meadows"
  }
};
```

## AnySerializer
On large objects, you can gain significantly by enabling [Compression mode](https://github.com/replaysMike/AnySerializer/wiki/Compression-Mode), however it is of little use on small objects.

**59** bytes (Compact mode)

```csharp
var bytes = person.Serialize(SerializerOptions.Compact);
```

**71** bytes (Standard mode)

```csharp
var bytes = person.Serialize();
```

## ProtoBuf
**32** bytes

```csharp
byte[] bytes = null;
using (var stream = new MemoryStream()) 
{
  Serializer.Serialize(stream, person);
  bytes = stream.ToArray();
}
```

## BinaryFormatter
**414** bytes

```csharp
byte[] bytes = null;
using(var stream = new MemoryStream())
{
  using(var formatter = new BinaryFormatter()
  {
    formatter.Serialize(stream, person);
  }
  bytes = stream.ToArray();
}
```
