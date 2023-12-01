## Simple scenario

Manually written source:

```csharp

public interface IPrintable
{
}

[BeaKona.GenerateAutoAs]
public partial class Person : IPrintable
{
}
```

Auto-generated accompanying source:

```csharp
partial class Person
{
   public IPrintable AsPrintable() => this;
}
```
<br>

## Method accessibility

Manually written source:

```csharp
internal interface IPrintable
{
}

[BeaKona.GenerateAutoAs]
public partial class Person : IPrintable
{
}
```

Auto-generated accompanying source:

```csharp
partial class Person
{
   internal IPrintable AsPrintable() => this;
}
```
<br>

## Interface hierarchy

Manually written source:

```csharp
public interface IBase
{
}

public interface IPrintable : IBase
{
}

[BeaKona.GenerateAutoAs(EntireInterfaceHierarchy = true)]
public partial class Person : IPrintable
{
}
```

Auto-generated accompanying source:

```csharp
partial class Person
{
   public IPrintable AsPrintable() => this;
   public IBase AsBase() => this;
}
```
<br>

## Omit System.* interfaces

Manually written source:

```csharp
public interface IPrintable
{
}

[BeaKona.GenerateAutoAs(SkipSystemInterfaces = true)]
public partial class Person : IPrintable, IEnumerable
{
}
```

Auto-generated accompanying source:

```csharp
partial class Person
{
   public IPrintable AsPrintable() => this;
}
```
<br>
