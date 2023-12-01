AutoAs is a .NET Standard 2.0 library that runs during compile-time.

Inside your .NET project:
1. Install NuGet package `BeaKona.AutoAsGenerator` or add `BeaKona.AutoAsGenerator.dll` as Analyzer to your Visual Studio `.csproj` file.
```xml
<ItemGroup>
   <Analyzer Include="absolute-or-relative-path-to\BeaKona.AutoAsGenerator.dll"/>
</ItemGroup>
```
2. Mark class as `partial`.
3. Append attribute `BeaKona.AutoAsAttribute`.

---

### Additional links

[Introducing C# source generators](https://devblogs.microsoft.com/dotnet/introducing-c-source-generators/)  
[Source Generators Cookbook](https://github.com/dotnet/roslyn/blob/master/docs/features/source-generators.cookbook.md)
