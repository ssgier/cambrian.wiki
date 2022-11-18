The `int` type represents integer values. Aside from not allowing non-integer values, it differs very little from `real`.

## Attributes
* `init`: the initial guess
* `scale`: order of magnitude used to scale an offset introduced by mutation (this parameter can be non-integer)
* `min` (optional): lower bound (inclusive)
* `max` (optional): upper bound (inclusive)

## Example Spec
```
x:
    type: int
    init: 1
    scale: 1.5
    min: -1
    max: 2
```

## Example Value
```
{"x": 0}
```

## Crossover
Not applicable.

## Mutation
With a certain probability (the mutation probability), add a number sampled from the Cauchy distribution with mean 0 and a scale proportional to the value specified in the `scale` attribute and then rounding to the nearest integer value. E.g. before: `{"x":0}`, after: `{"x":2}`.