Some delegates in the project can accept arguments, but you don't always need to pass them.

For that purpose, the project provides the `Unit` type —  a lightweight empty struct that lets you satisfy delegate signatures without allocating or passing any meaningful data. See the example below.

> [!WARNING]
> The `Unit` should always be passed as `default(Unit)` to avoid unnecessary allocations.

```csharp
var tab = Utf8Buffer.StringScope(default(Unit), static (scoped ref buffer, in _) =>
{
    buffer.AllocateAppend(Utf8Chars.Space, 4);
});
```

> [!TIP]
> The `Unit` is especially useful when working with `Utf8Buffer` and `ILanguageCompiler`.

