# Equation Solver

Namespace: `MarcusMedina.Maths.Algebra.Solvers`

`EquationSolver` provides both closed-form and numerical methods for solving `f(x) = 0`.

## Linear — `ax + b = 0`

```csharp
double x = EquationSolver.SolveLinear(a: 3, b: -9);  // x = 3
```

## Quadratic — `ax² + bx + c = 0`

```csharp
double[] roots = EquationSolver.SolveQuadratic(a: 1, b: -5, c: 6);
// [3, 2]  — two distinct roots
```

Returns:
- Two roots when discriminant > 0
- One root when discriminant = 0
- Empty array when discriminant < 0 (complex roots)

## Bisection (numerical)

```csharp
double root = EquationSolver.SolveBisection(
    f: x => Math.Cos(x) - x,
    low: 0, high: 1,
    tolerance: 1e-10);
```

Requires `f(low)` and `f(high)` to have opposite signs.

## Newton-Raphson (numerical)

```csharp
var f  = AlgebraParser.Parse("x^3 - 2");
var fp = f.Differentiate("x");

double root = EquationSolver.SolveNewton(
    f:            x => f.Evaluate("x", x),
    fPrime:       x => fp.Evaluate("x", x),
    initialGuess: 1.0);
// ≈ 1.2599  (cube root of 2)
```

Newton-Raphson converges quadratically near the root — much faster than bisection when the derivative is available.
