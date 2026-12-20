<h1 align="center">
  <a href="https://altophp.com/bezier">
    <img src=".github/alto-bezier.svg" alt="ALTO Bezier">
  </a>
</h1>

ALTO Bezier evaluates, splits, and measures quadratic, cubic, quintic, and
N-order Bézier curves with immutable value objects and a numerically stable
De Casteljau implementation.

<p align="center">
  <a href="https://github.com/altophp/bezier"><img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.3+-1e40af?logoColor=white&amp;labelColor=000"></a>
  <a href="https://github.com/altophp/bezier/actions"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/altophp/bezier/CI.yml?branch=main&amp;label=Tests&amp;logoColor=white&amp;logoSize=auto&amp;labelColor=000&amp;color=2563eb"></a>
  <a href="https://packagist.org/packages/alto/bezier"><img alt="Packagist Version" src="https://img.shields.io/packagist/v/alto/bezier?label=Stable&amp;logoColor=white&amp;logoSize=auto&amp;labelColor=000&amp;color=4ba3f7"></a>
  <a href="https://github.com/sponsors/smnandre"><img alt="GitHub Sponsors" src="https://img.shields.io/github/sponsors/smnandre?logo=github-sponsors&amp;logoColor=4ba3f7&amp;logoSize=auto&amp;label=%20Sponsor&amp;labelColor=000&amp;color=2979ff"></a>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/github/license/altophp/bezier?label=License&amp;logoColor=white&amp;logoSize=auto&amp;labelColor=000&amp;color=1e40af"></a>
</p>

## Installation

Install ALTO Bezier with Composer:

```bash
composer require alto/bezier
```

ALTO Bezier requires PHP 8.3 or later and has no other dependency.

## Quick Start

Create a cubic curve, then evaluate, split, and differentiate it:

```php
use Alto\Bezier\CubicCurve;
use Alto\Bezier\Point;

$curve = new CubicCurve(
    new Point(0, 0),
    new Point(40, 160),
    new Point(160, -40),
    new Point(200, 120)
);

$mid = $curve->pointAt(0.5);
[$left, $right] = $curve->split(0.4);
$heading = $curve->tangent(0.5);
```

`$mid` is the point `(100, 60)`, `$left` and `$right` are two new
`CubicCurve` instances, and `$heading` is the unit tangent at `t = 0.5`.

## Other curve types

```php
use Alto\Bezier\QuadraticCurve;
use Alto\Bezier\NOrderCurve;
use Alto\Bezier\Point;

$quadratic = new QuadraticCurve(
    new Point(0, 0),
    new Point(50, 120),
    new Point(120, 0)
);

$wave = new NOrderCurve(...array_map(
    fn(int $i) => new Point($i * 20, sin($i / 2) * 40 + 60),
    range(0, 7)
));
```

## Export to SVG

`toArray()` returns the control points as `[x, y]` pairs:

```php
$path = sprintf(
    'M %s C %s, %s, %s',
    ...array_map(fn (array $point): string => implode(' ', $point), $curve->toArray())
);

// M 0 0 C 40 160, 160 -40, 200 120
```

## Features

- Quadratic, cubic, quartic, quintic, and arbitrary N-order curves that all share the same API
- Point evaluation: `pointAt(t)` and constant-speed `pointAtDistance(distance)` helpers
- Curve subdivision with `split(t)` for tessellation or editing workflows
- Differential geometry helpers: derivatives, tangents, normals
- Arc-length calculation and arc-length parameterization with configurable sampling
- Intersection detection between any two curves
- Bounding boxes and evenly spaced point generators for export to SVG, canvas, or WebGL
- Immutable, readonly classes with no external dependencies

## Advanced

- **Arc length & constant-speed motion**: `length($samples)` returns the numerical arc length, while
  `pointAtDistance($distance, $samples)` maps real distances back to coordinates.
- **Intersections**: `$curveA->intersections($curveB, tolerance: 0.25, maxDepth: 18)` delivers intersection points along
  with their `t` parameters on each curve.
- **Numeric tuning**: increase sampling (default 100) for long or intricate paths to improve accuracy for arc-length and
  parameterization routines.
- **Bounding boxes and grids**: `boundingBox()` exposes width/height/corners, and `points($interval)` streams evenly
  spaced points for tessellation or hit-testing.

## Documentation

- [Documentation home](docs/index.md)
- [Installation](docs/installation.md)
- [Getting started](docs/getting-started.md)
- [Curves](docs/curves.md)
- [Operations](docs/operations.md)
- [Recipes](docs/recipes.md)

## Contributing

Contributions of all kinds are welcome. Visit the
[project on GitHub](https://github.com/altophp/bezier) to
[report a bug](https://github.com/altophp/bezier/issues/new),
[suggest a feature](https://github.com/altophp/bezier/issues/new), or
[open a pull request](https://github.com/altophp/bezier/pulls).

Before submitting code, run:

```bash
# Runs PHP CS Fixer, PHPStan, and PHPUnit
composer qa
```

Changes to public behavior should include tests and documentation.

## Support

ALTO Bezier is open source and independently maintained by
[Simon André](https://smnandre.dev). If it is useful to your work, you can
support its continued development through
[GitHub Sponsors](https://github.com/sponsors/smnandre).

Sharing the package or
[starring it on GitHub](https://github.com/altophp/bezier) also helps.

## License

ALTO Bezier is released by [ALTO PHP](https://altophp.com) under the
[MIT License](LICENSE).
