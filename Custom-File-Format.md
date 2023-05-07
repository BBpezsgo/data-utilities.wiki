# Custom File Format

## Syntax
Here is an example of what the file format looks like:
```
SomeField: Valuevalue
SomeObject: {
  NestedField: "hello"
  Number: 69
  Bool: yes
  AnotherBool: true
}
SomeList: [ element1 "element2" 3 false ]
AnotherList: [ { field: yes } no ]
```
I don't know what else to say about the syntax. I've talked enough. Next:

## Parse
To parse it, use the `DataUtilities.ReadableFileFormat.Parser.Parse(string data)` static method.
You will get back a value of type `Value`.

## Nodes
There is the cleaned definition of the `Value` struct:
```cs
struct Value
{
  // The type of this node.
  public ValueType Type;

  // Returns the raw literal value, or null if none.
  public string String  { ... }
  // Returns the float literal value, or null if the literal value cannot be parsed to a float value.
  public float? Float { ... }
  // Returns the int literal value, or null if the literal value cannot be parsed to a int value.
  public int? Int { ... }
  // Returns the bool literal value, or null if the literal value cannot be parsed to a bool value.
  public bool? Bool { ... }
  // Returns the array equivalent of the object value, or null if the node has no child named "Length", or an IndexOutOfRange exception occur.
  public Value[] Array { ... }

  public bool IsNull { ... }
  public bool IsEmpty { ... }

  public Value this[string name] { ... }
  public Value this[params string[] names] { ... }
  public Value this[int name] { ... }

  public bool TryGetNode(string name, out Value value) { ... }

  // Returns true if the object value has a child named name, otherwise false.
  public bool Has(string name) { ... }
  public Value? TryGetNode(string name) { ... }

  public bool RemoveNode(string name) { ... }

  public T Reference<T>(Dictionary<string, T> map) { ... }

  // Converts the object value to a dictionary where the Key is the name of the child node and Value is the child node.
  public Dictionary<string, Value> Dictionary() { ... }

  // Converts the node to its text equivalent. The result can be parsed back to Value with the Parser
  public string ToSDF(bool minimal = false) { ... }

  // Converts the node to json. The result can be parsed back to Value with the Json.Parser
  public string ToJSON(bool minimal = false) { ... }

  public override bool Equals(object obj) { ... }
  public bool Equals(Value obj) { ... }

  public static implicit operator Value(bool v) { ... }
  public static implicit operator Value(int v) { ... }
  public static implicit operator Value(float v) { ... }
  public static implicit operator Value(Value[] v) { ... }

  [System.Flags]
  public enum CombineOptions : ushort
  {
    OVERRIDE_LITERAL_WITH_OBJECT,
    OVERRIDE_LITERAL_WITH_LITERAL,
    OVERRIDE_OBJECT_WITH_LITERAL,
  }

  public const CombineOptions DefaultCombineOptions = CombineOptions.OVERRIDE_LITERAL_WITH_LITERAL;

  // Combines "other" with "this".
  // "this" will be the base object!
  public void Combine(Value other, CombineOptions flags = DefaultCombineOptions) { ... }

  // Combines "b" with "a".
  // "a" will be the base object!
  public static void Combine(Dictionary<string, Value> a, Dictionary<string, Value> b, CombineOptions flags = DefaultCombineOptions) { ... }

  public Location Location { ... }

  public IReadOnlyCollection<string> ChildNames { ... }

  public T Deserialize<T>() where T : IDeserializableText { ... }
}

```
Ugh where should I start... So..
A `Value` has a `Type` field, which defines the type of the `Value`: object, meaning it has child elements, or literal, meaning it has only a text value.

### Literal Node
You can get its text content with the `String` property.
If you don't want text, you can use the following properties so that the text content is automatically converted according to your needs:
- `Int`
> This returns a numeric value of type `int', or `null` if the text content cannot be converted to int.
- `Float`
> This returns a numeric value of type `float', or `null` if the text content cannot be converted to float.
- `Bool`
> This returns a value of type `bool`, or `null` if the text content cannot be converted to bool.
> Here is the text-to-bool conversion look-up table:
> |String|Bool|
> |---|---|
> |"true"|true|
> |"false"|false|
> |"yes"|true|
> |"no"|false|
> |"1"|true|
> |"0"|false|
>
> Whitespace characters are trimmed from the ends of the text content (`string.Trim()`) and converted to lowercase (`string.ToLower()`) before searching for the appropriate value.

### Object Node
You can use the indexer to retrieve one of the child elements by name.

If the object looks like a list, you can retrieve the value of the list with the `Array` property.
An object is a list if the object has a child element named "Length" (which contains an integer) and as many child elements named numbers and numbered from 0 to Length. If even one of these is not met, the `Array` property will return `null`.

You can retrieve the child elements not only with the indexer: you can also use the following methods:
- `TryGetNode(string name, out Value value)`
> If the child element exists, it returns `true`, otherwise it returns `false`.
- `TryGetNode(string name)`
> If the child element exists, it returns the child element, otherwise it returns `null`.

You can check if a certain child element exists with the `Has(string name)` method, which returns true if the child element exists, and false otherwise.

### Combine Nodes
You can merge two nodes with the `Combine` method.