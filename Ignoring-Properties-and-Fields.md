To ignore properties/fields for serialization you can specify to use any of the following attributes: `[IgnoreDataMember]`, `[NonSerializable]`, `[JsonIgnore]`

```csharp
var originalObject = new MyComplexObject(1, "A string");
var bytes = Serializer.Serialize();
var restoredObject = Serializer.Deserialize<MyComplexObject>(bytes);

public class MyComplexObject
{
  public int Id { get; }
  [IgnoreDataMember]
  public string Name { get; }
}
```

### Disabling attribute ignores

It may be desired to ignore attributes when performing serialization, especially in scenarios with pre-existing attributes put in place for other reasons. To disable ignore attributes from being serialized/deserialized:

```csharp
var originalObject = new MyComplexObject(1, "A string");
var bytes = Serializer.Serialize(options.DisableIgnoreAttributes);
var restoredObject = Serializer.Deserialize<MyComplexObject>(bytes, options.DisableIgnoreAttributes);
```