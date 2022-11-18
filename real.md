The `real` type represents floating point values.

## Attributes
* `init`: the initial guess
* `scale`: order of magnitude used to scale an offset introduced by mutation
* `min` (optional): lower bound (inclusive)
* `max` (optional): upper bound (inclusive)

## Example Spec
```
x:
    type: real
    init: 1.0
    scale: 0.1
    min: -1
    max: 1.5
```

## Example Value
```
{"x": 0.1}
```

## Crossover
Not applicable.

## Mutation
With a certain probability (the mutation probability), add a number sampled from the Cauchy distribution with mean 0 and a scale proportional to the value specified in the `scale` attribute. E.g. before: `{"x":0.2}`, after: `{"x":0.35}`.