# Custom File Format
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

To parse it, use the `DataUtilities.ReadableFileFormat.Parser.Parse(string data)` static method.
You will get back a value of type `Value`.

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
}

```