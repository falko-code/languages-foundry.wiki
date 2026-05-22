### Why we need `ISafeStruct`

Any structure can be created with the `default` keyword. As we all know, when a structure is created as `default`, its constructor is not called.

This can become a problem when we need to validate a default-created structure — sometimes we have to check many fields at once and execute complex logic just to determine whether the struct was properly initialized.

Sometimes a default structure is acceptable, and sometimes it is not — either way, we need a reliable way to know whether the constructor was invoked or the struct was just zero-initialized.

For that purpose, the project provides the `ISafeStruct` interface. When a struct implements it, the interface exposes an `IsInit` property that indicates whether the struct was created via a constructor or produced by `default`.

### The `ISafeStruct` can be implemented in two ways

#### Declare `IsInit` as a property initialized to `true`

```csharp
struct MyStruct : ISafeStruct
{
    public bool IsInit { get; } = true;
    // other fields...
}
```

#### Derive `IsInit` from another field

Storing `IsInit = true` always adds an extra field to the struct. If another field can already tell you whether the struct was initialized, you can derive `IsInit` from it to save memory:

```csharp
struct MyStruct : ISafeStruct
{
    public bool IsInit => Ids.IsDefault is false;
    public required ImmutableArray<int> Ids { get; init; }
    // other fields...
}
```

> [!WARNING]
> The second pattern only works if the chosen field has a meaningful distinction between its `default` and initialized states. For example, an `ImmutableArray<int>` can be empty (length 0) when initialized, but it is `null` (i.e. `IsDefault == true`) when zero-initialized via `default` — making it a reliable indicator.

### The `ISafeStruct` is easy to validate

The second benefit of `ISafeStruct` is fast validation. The project provides `StructArgumentException` with a `ThrowIfNotInit` method for fluent argument checks:

```csharp
StructArgumentException.ThrowIfNotInit(in myStructure);
```

> [!TIP]
> Prefer `StructArgumentException.ThrowIfNotInit` over manual `IsInit` checks at method entry points — it keeps argument validation concise and consistent across the codebase.