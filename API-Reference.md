# API Reference

## `Algebra` — entry points

Namespace: `MarcusMedina.Maths.Algebra.Builders`

| Member | Type | Description |
|--------|------|-------------|
| `Algebra.X` | `VariableExpression` | Variable named "x" |
| `Algebra.Y` | `VariableExpression` | Variable named "y" |
| `Algebra.Var(name)` | `VariableExpression` | Custom variable |
| `Algebra.Pi` | `ConstantExpression` | π |
| `Algebra.E` | `ConstantExpression` | e |

## `IAlgebraExpression` — fluent operations

Namespace: `MarcusMedina.Maths.Algebra.Extensions`

### Arithmetic

| Method | Description |
|--------|-------------|
| `.Add(expr / double)` | Addition |
| `.Subtract(expr / double)` | Subtraction |
| `.Multiply(expr / double)` | Multiplication |
| `.Divide(expr / double)` | Division |
| `.Power(expr / double)` | Exponentiation |
| `.Negate()` | Unary minus |

### Shortcuts

| Method | Equivalent |
|--------|-----------|
| `.Square()` | `.Power(2)` |
| `.Cube()` | `.Power(3)` |
| `.Sqrt()` | `sqrt(expr)` |

### Evaluation & transformation

| Method | Returns | Description |
|--------|---------|-------------|
| `.Evaluate(vars?)` | `double` | Numeric evaluation |
| `.Evaluate(name, value)` | `double` | Single-variable shorthand |
| `.Differentiate(variable)` | `IAlgebraExpression` | Symbolic derivative |
| `.Substitute(name, value)` | `IAlgebraExpression` | Replace variable with constant |
| `.Simplify()` | `IAlgebraExpression` | Constant folding |
| `.ToString()` | `string` | Human-readable form |
| `.ToLaTeX()` | `string` | LaTeX notation |

## `AlgebraParser`

Namespace: `MarcusMedina.Maths.Algebra.Parsers`

```csharp
IAlgebraExpression AlgebraParser.Parse(string expression)
```

Supports: `+` `-` `*` `/` `^`, parentheses, variables, and functions:
`sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `sqrt`, `exp`, `ln`, `log`, `log10`, `floor`, `ceiling`, `abs`
