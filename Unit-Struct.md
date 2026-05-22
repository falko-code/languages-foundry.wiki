Some delegates in project can try to get always arguments, but you dont always need to put arguments inside by logic and process them.

For that purposes project have Unit element, that give you very optimzied ability to add empty arguments if you dont need that. Like on example down.

```csharp
var tab = Utf8Buffer.StringScope(default(Unit), static (scoped ref buffer, in _) =>
{
    Utf8Char space = " "u8;
    buffer.AllocateAppend(space, 4);
});
```

> [!WARNING]
> Unit need always create as `default(Unit)`, for avoid allocations.

The Unit can be useful when you work with Utf8Buffer and ILangaugeCompiler for avoid cath hod in lamdas and do lambdas static.