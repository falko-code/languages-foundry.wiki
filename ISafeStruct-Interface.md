Any structures can be created as with `default` keyword. As we all know, if structure created as default, constructor of structure will be not called. 

The problems with default created structure can be when we trying to check the. Sometimes we need to check a lot fields one default and do complex logic.

Also sometimes is default structure is can be something okay, and we need to know, Constructure of structure been invoked or now.

So the current project present `ISafeStruct` interface. If struct is implement, that provides `IsInit` field for check. Structure been created from contractor or as default.

We can use `ISafeStruct` interface as pattern in 2 ways:

Declare property as equals to true:

```csharp
struct MyStruct : ISafeStruct
{
    public bool IsInit { get; } = true;
    // other fields...
}
```

But IsInit to true always creates one more field in structure, sometimes we can orient to other fields for understand, and safe some memory as:

```csharp
struct MyStruct : ISafeStruct
{
    public bool IsInit => Ids.IsDefault is false;
    public required ImmutableArray<int> Ids { get; init; }
    // other fields...
}
```

Second pattern can be used only if that reference as structure is init but not default
For example array can be 0 length, is default, but null array is not init.

So its need to cost in conditions. 

Second why we have ISafeStructure is ability to check that fast, for that we present `StructArgumentException` class, with ThrowIfNotInit method that you can use for fluent checks in code for arguments:
```csharp
StructArgumentException.ThrowIfNotDefault(in myStructure);
```