The `variant` type represents a singleton map where the value can be one of a list of user defined types and the key is the user defined name of that type.

## Attributes
* `init`: the name of the initial type

## Example Spec
```
x:
    type: variant
    init: foo
    foo:
        type: bool
        init: false
    bar:
        type: real
        init: 0.0
        scale: 1.0
```

## Example Value
```
{
  "x": {
    "foo": true
  }
}
```

## Crossover
Determine the result type name. This is done by applying the selection operator to the population and copying the type name from the selected individual. Extract all individuals where the determined type name is the present variant into a sub-population. Over the sub-population, recurse into the type of the value.

## Mutation
With a certain probability (the mutation probability), replace by a random variant, instantiating the initial guess of that variant. Regardless of whether replacement took place, recurse into the type of the value.

##### Example
Before mutation:
```
{
  "x": {
    "foo": true
  }
}
```

After mutation:
```
{
  "x": {
    "bar": 0.01
  }
}
```