The whole thing is based on [`System.BitConverter.GetBytes`](https://learn.microsoft.com/en-us/dotnet/api/system.bitconverter.getbytes).

# Serialization
To serialize a data structure, create an instance of the `DataUtilities.Serializer.Serializer` class.
## Basic serialization
You can use the following methods to serialize base types:
- `Serialize(short v)`
- `Serialize(ushort v)`
- `Serialize(int v)`
- `Serialize(uint v)`
- `Serialize(float v)`
- `Serialize(double v)`
- `Serialize(long v)`
- `Serialize(ulong v)`
> After converting the numeric types into a byte array, if the current system stores the bytes in Little-endian order ([`System.BitConverter.IsLittleEndian`](https://learn.microsoft.com/en-us/dotnet/api/system.bitconverter.islittleendian)), the array is reversed to be cross-platform.
- `Serialize(char v)`
- `Serialize(bool v)`
- `Serialize(byte v)`
- `Serialize(string v)`
- `Serialize(Half v)`
> String serialization is slightly optimized as follows: If the string contains characters that cannot be written in 1 byte, then the characters are automatically stored in 2 bytes, otherwise all characters are stored in 1 byte. An extra byte is placed between the length of the text and its content to determine the size of the characters. After the string is serialized it looks something like this: `[4 bytes - length][1 byte - character length][the characters]`

## Object serialization
You can use the following methods to serialize user-defined data structures:
- `SerializeObject<T>(ISerializable<T> v)`
> Idk why this method exists:
- `Serialize<T>(T v, Action<Serializer, T> callback)`

## Array serialization
You can use the following methods to serialize arrays:
- `SerializeArray<T>(T[] v, INTEGER_TYPE length)`
- `SerializeArray<T>(T[][] v, INTEGER_TYPE length)`
- `SerializeArray<T>(T[][][] v, INTEGER_TYPE length)`

The `INTEGER_TYPE` enum determines how many bytes the length should be stored in. Defaults to `INTEGER_TYPE.INT32`.
```cs
enum INTEGER_TYPE
{
  INT8,
  INT16,
  INT32,
}
```

`T` cannot be other than what is defined in [Supported generic types](https://github.com/BBpezsgo/data-utilities/wiki/Data-Serialization/_edit#supported-generic-types).

You can use the following method to serialize arrays of any type:
- `SerializeArray<T>(T[] v, System.Action<Serializer, T> callback)`

The `callback` is called for each element, so you can serialize the elements however you like.

You can use the following method to serialize arrays of user-defined data structures:
- `SerializeArray<T>(ISerializable<T>[] v)`

## Dictionary serialization
You can use the following methods to serialize `System.Collections.Generic.Dictionary`:
- `Serialize<TKey, TValue>(Dictionary<TKey, TValue> v)`
- `Serialize<TKey, TValue>(Dictionary<TKey, TValue> v, Action<Serializer, TValue> keySerializer)`
- `Serialize<TKey, TValue>(Dictionary<TKey, TValue> v, Action<Serializer, TValue> valueSerializer)`
- `Serialize<TKey, TValue>(Dictionary<TKey, TValue> v, Action<Serializer, TValue> keySerializer, Action<Serializer, TValue> valueSerializer)`

`TKey` and `TValue` cannot be other than what is defined in [Supported generic types](https://github.com/BBpezsgo/data-utilities/wiki/Data-Serialization/_edit#supported-generic-types).

## Supported generic types:

Supported TKey and TValue types:
- `byte`
- `bool`
- `short`
- `ushort`
- `char`
- `Half`
- `int`
- `uint`
- `float`
- `double`
- `long`
- `ulong`
- `string`
- `ReadableFileFormat.Value`