# Welcome to the AnySerializer
Welcome to the official AnySerializer documentation wiki! In here, you will find a few snippets and further information about AnySerializer. You may want to read the introductory [README](https://github.com/replaysMike/AnySerializer/blob/master/README.md) before continuing for basic usage examples.

## Installation
Install AnySerializer from the Package Manager Console:

```
PM> Install-Package AnySerializer
```

## Compatibility
AnySerializer is compatible with .Net Standard 2.0+ and .Net Framework 4.0+

The only dependencies AnySerializer has is for Newtonsoft.Json and that's purely for attributes. We may look at removing that dependency to keep the library lean.

## Performance
Performance
AnySerializer has not yet been optimized for performance and that is planned shortly. The core ideology behind AnySerializer was to support a wide range of serialization challenges rather than being super fast. It's a tool to solve problems.

## Getting Started
Getting started with AnySerializer is very simple:

```csharp
using AnySerializer;

var originalObject = new SomeComplexTypeWithDeepStructure();
var bytes = Serializer.Serialize(originalObject);
var restoredObject = Serializer.Deserialize<SomeComplexTypeWithDeepStructure>(bytes);
```

## Tracking Issues
I'm very interested in expanding unsupported scenarios. If you find that AnySerializer isn't working for you please file a new issue and I'll work towards adding support for it immediately. To be of most assistance please include a class example that I can use to reproduce the issue.