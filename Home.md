# MarcusMedina.Maths.Algebra

Fluent API for symbolic algebra in C# — build, evaluate, differentiate and parse mathematical expressions.

Think of it as **LINQ for mathematics**: instead of chaining operations on collections, you chain them on algebraic expressions.

```bash
dotnet add package MarcusMedina.Maths.Algebra
```

## Pages
- [[Getting Started]]
- [[API Reference]]
- [[Equation Solver]]
- [[Migration from FluentBuilders.Algebra]]

## Quick Example

```csharp
using MarcusMedina.Maths.Algebra.Builders;
using MarcusMedina.Maths.Algebra.Extensions;

var expr = Algebra.X.Square().Add(Algebra.X.Multiply(3)).Subtract(7);
Console.WriteLine(expr);                   // (x^2 + 3*x) - 7
Console.WriteLine(expr.Evaluate("x", 2)); // -5
Console.WriteLine(expr.Differentiate("x")); // (2*x + 3)
Console.WriteLine(expr.ToLaTeX());        // (x^{2} + 3 \cdot x) - 7
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Maths.Algebra/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Maths.Algebra)
