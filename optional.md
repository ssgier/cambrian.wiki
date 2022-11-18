The `optional` type represents a value that may or may not be present. This is equivalent to the optional types in most common programming language libraries.

## Attributes
* `initPresent`: whether the value is present in an initial guess
* `valueType`: the data type of the contained value

## Example Spec
```
x:
    type: optional
    initPresent: false
    valueType:
        type: real
        init: 0.0
        scale: 0.1
```

## Examples
Absent value:
```
{"x": null}
```

Present value:
```
{"x": 1.0}
```

## Crossover
Determine whether or not the result is a present of absent value. This is done by applying the selection operator to the population and checking whether the value is present on the selected individual. If it is, then the result will also be a present value, otherwise it will be an absent value. If the result is a present value, extract the individuals where the value is present into a sub-population. Over the extracted sub-population, recurse into the contained value type.

## Mutation
With a certain probability (the mutation probability), flip the present value into an absent one or the absent value into a present one, respectively. In the latter case, instante the initial guess. If the result is a present value, regardless of whether or not the flip took place, recurse into the contained value type.

##### Example
Before mutation:
```
{"x": null}
```

After mutation:
```
{"x": 0.001}
```