# Reader/Writer
[JsonReader<>](https://github.com/Tornhoof/SpanJson/blob/master/SpanJson/JsonReader.cs) and [JsonWriter<>](https://github.com/Tornhoof/SpanJson/blob/master/SpanJson/JsonWriter.cs) are the basic types for reading/writing data, both work on arrays of the underlying symbol type (byte for UTF8 and char for UTF16). Both types are ref structs to be able have a  ``Span`` field for the data.
Both types are marked partial and the actual implementations of the individual Read/Write methods are in:
1. https://github.com/Tornhoof/SpanJson/blob/master/SpanJson/JsonWriter.Utf16.cs
2. https://github.com/Tornhoof/SpanJson/blob/master/SpanJson/JsonWriter.Utf8.cs
3. https://github.com/Tornhoof/SpanJson/blob/master/SpanJson/JsonReader.Utf16.cs
4. https://github.com/Tornhoof/SpanJson/blob/master/SpanJson/JsonReader.Utf8.cs

The respective Read/Write are mostly using ``Utf8Formatter/Utf8Parser`` and/or the ``<type>.TryParse/TryFormat`` API from .NET Core 2.1.

# Formatters
## BCL Types
Using JsonReader<> and JsonWriter<> directly are the formatters for the individual types. Several built-in types from the base class library (BCL) are generated via [T4 template](https://github.com/Tornhoof/SpanJson/blob/master/SpanJson/Formatters/BclFormatter.tt), including versions for Nullable (where applicable), Arrays, Lists and obvious UTF8 and UTF16. Each generated Formatter has a static Default property for easier access.

## Lists/Arrays/Enums/Dictionaries/Enumerables/Nullable
Using the BCL Formatters directly are the more specialized formatters, which solve a specific problem, e.g. list serialization/deserialization. The technical concept is identical to the formatters for the bcl types, e.g. static Default property. There is an enum formatter for strings and one for integers.

## Dynamic
Dynamic is a special formatter, where the actual casting to the concrete type is delayed until the user needs it, internally ``SpanJsonDynamicObject`` et. al. work on either byte arrays or char arrays.

## Complex Types
The [ComplexFormatter](https://github.com/Tornhoof/SpanJson/blob/master/SpanJson/Formatters/ComplexFormatter.cs) is by far the most complex formatter in SpanJson.

### Serialization
The serialization part is straight forward, it writes the object braces and then 
If the type-to-be-serialized is not sealed or a struct a runtime check is done against the actual type of the value supplied and the runtime formatter is invoked if the type is e.g. a derived one and not the member type anymore.

## Runtime
Responsible for invoking the appropriate formatter for the concrete type supplied at runtime.


# Resolver
The individual resolvers are necessary to allow for different behaviour during serialization/deserialization, e.g. ignoring nulls or changing the case to CamelCase.