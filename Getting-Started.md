# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Maths.Algebra
```

Requires .NET 10+

## Build expressions

```csharp
using MarcusMedina.Maths.Algebra.Builders;
using MarcusMedina.Maths.Algebra.Extensions;

// x^2 + 2x + 1
var expr = Algebra.X.Square()
    .Add(Algebra.X.Multiply(2))
    .Add(1);
```

## Evaluate

```csharp
double result = expr.Evaluate("x", 3);  // 9 + 6 + 1 = 16

// Multiple variables
var vars = new Dictionary<string, double> { ["x"] = 3, ["y"] = 4 };
double r = expr.Evaluate(vars);
```

## Parse from string

```csharp
using MarcusMedina.Maths.Algebra.Parsers;

var expr = AlgebraParser.Parse("3*x^2 + sin(x) - 1");
Console.WriteLine(expr.Evaluate("x", Math.PI));
```

## Differentiate

```csharp
var f = AlgebraParser.Parse("x^3 + 2*x");
var df = f.Differentiate("x");   // 3*x^2 + 2
```

## LaTeX export

```csharp
var expr = Algebra.X.Add(1).Power(2);
Console.WriteLine(expr.ToLaTeX());  // (x + 1)^{2}
```

## Built-in constants

```csharp
Algebra.Pi   // π ≈ 3.14159…
Algebra.E    // e ≈ 2.71828…
```
