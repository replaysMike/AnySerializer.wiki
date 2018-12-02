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

* AnySerializer: **59** bytes
* ProtoBuf: **32** bytes
* BinaryFormatter: **414** bytes

## AnySerializer
On large objects you can gain significantly by enabling [Compression mode](https://github.com/replaysMike/AnySerializer/wiki/Compression-Mode), however it is of little use on small objects.

**59** bytes (Compact mode)

```csharp
var bytes = person.Serialize(SerializerOptions.Compact);
```

Data stored:
```
`[settings] 1 byte`
Person
`[objectTypeId] 1 byte`
`[length] 2 bytes`
`[objectReferenceId] 2 bytes`
  `[objectTypeId] 1 byte`
  `[length] 2 bytes`
  `[objectReferenceId] 2 bytes`
  Id, 4 bytes
  `[objectTypeId] 1 byte`
  `[length] 2 bytes`
  `[objectReferenceId] 2 bytes`
  Name, 5 bytes
`[objectTypeId] 1 byte`
`[length] 2 bytes`
`[objectReferenceId] 2 bytes`
  Address
    `[objectTypeId] 1 byte`
    `[length] 2 bytes`
    `[objectReferenceId] 2 bytes`
    Line1, 7 bytes
    `[objectTypeId] 1 byte`
    `[length] 2 bytes`
    `[objectReferenceId] 2 bytes`
    Line2, 12 bytes
```

**71** bytes (Standard mode)

```csharp
var bytes = person.Serialize();
```

Data stored:
```
`[settings] 1 byte`
Person
`[objectTypeId] 1 byte`
`[length] 4 bytes`
`[objectReferenceId] 2 bytes`
  `[objectTypeId] 1 byte`
  `[length] 4 bytes`
  `[objectReferenceId] 2 bytes`
  Id, 4 bytes
  `[objectTypeId] 1 byte`
  `[length] 4 bytes`
  `[objectReferenceId] 2 bytes`
  Name, 5 bytes
`[objectTypeId] 1 byte`
`[length] 4 bytes`
`[objectReferenceId] 2 bytes`
  Address
    `[objectTypeId] 1 byte`
    `[length] 4 bytes`
    `[objectReferenceId] 2 bytes`
    Line1, 7 bytes
    `[objectTypeId] 1 byte`
    `[length] 4 bytes`
    `[objectReferenceId] 2 bytes`
    Line2, 12 bytes
```

## ProtoBuf
ProtoBuf requires very little additional data to store information, because it doesn't need to store any type data with the header. It does however require at least minimal attribute decoration through the use of `[ProtoContract]` and `[ProtoMember]`.

**32** bytes

```csharp
byte[] bytes = null;
using (var stream = new MemoryStream()) 
{
  Serializer.Serialize(stream, person);
  bytes = stream.ToArray();
}
```

Data stored:
```
`[length] 4 bytes`
Id, 4 bytes
Name, 5 bytes
Address
Line1, 7 bytes
Line2, 12 bytes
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
