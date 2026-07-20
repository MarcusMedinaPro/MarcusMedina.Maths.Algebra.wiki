# Migration from FluentBuilders.Algebra

`MarcusMedina.Maths.Algebra` replaces `MarcusMedina.Fluent.Maths.Algebra` (originally `FluentBuilders.Algebra`).

## Step 1 — Swap package

```bash
dotnet remove package MarcusMedina.Fluent.Maths.Algebra
dotnet add package MarcusMedina.Maths.Algebra
```

## Step 2 — Update namespaces

```csharp
// Before
using MarcusMedina.Fluent.Maths.Algebra.Builders;
using MarcusMedina.Fluent.Maths.Algebra.Extensions;
using MarcusMedina.Fluent.Maths.Algebra.Parsers;
using MarcusMedina.Fluent.Maths.Algebra.Evaluators;

// After
using MarcusMedina.Maths.Algebra.Builders;
using MarcusMedina.Maths.Algebra.Extensions;
using MarcusMedina.Maths.Algebra.Parsers;
using MarcusMedina.Maths.Algebra.Evaluators;
```

All classes, methods, and behavior are identical — just the root namespace changed. Note: there is no `Solvers` namespace in this package (see [[Equation Solver]] for what's actually available).

## Version history

| Package | Status |
|---------|--------|
| `FluentBuilders.Algebra` | Deprecated |
| `MarcusMedina.Fluent.Maths.Algebra` | Deprecated |
| `MarcusMedina.Maths.Algebra` | **Active** |
