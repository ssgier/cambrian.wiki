The `enum` type represents a selection of user specified strings. This is equivalent to enum types in most common programming languages.

## Attributes
* `init`: the initial guess

## Example Spec
```
x:
    type: enum
    init: bar
    values:
    - foo
    - bar
    - baz
```

## Example Value
```
{"x": "foo"}
```

## Crossover
Not applicable.

## Mutation
Replacing with a randomly selected value.