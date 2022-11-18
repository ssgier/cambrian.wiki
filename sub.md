The `sub` type represents a grouping of parameters of different types. If a group of parameters is likely to be correlated or otherwise related, the user should consider specifying them within a `sub`. This will influence the crossover operation: they are more likely to be selected together than they would otherwise.

The `sub` type is also the default type when the `type` attribute is not provided. In practice, most problems will have an implicit `sub` as the root node of the spec. This also holds for many of the examples provided throughout this wiki. A non-`sub` root node can be specified by explicitly providing the `type` attribute at top level. For instance, if the parameter space consisted of a single boolean parameter, the spec might look like this:
```
type: bool
init: true
```

## Attributes
None.

## Example Spec
The following spec contains two `sub` nodes: the root node and the nested `bar` node:
```
foo:
    type: bool
    init: false
bar:
    type: sub # can be omitted
    x:
        type: real
        init: 0.0
        scale: 1.0
    y:
        type: real
        init: 0.0
        scale: 1.0
```

## Example Value
```
{
  "foo": false,
  "bar": {
    "x": 0.1,
    "y": 0.2
  }
}
```

## Crossover
With a certain probability (the crossover probability), recurse into the children. Otherwise, apply the selection operator on the population and copy the whole tree from the selected individual.
##### Example
Existing individual 1:
```
{
  "foo": false,
  "bar": {
    "x": 0.0,
    "y": 0.0
  }
}
```
Existing individual 2:
```
{
  "foo": true,
  "bar": {
    "x": 1.0,
    "y": 1.0
  }
}
```
Possible crossover result where crossover stops at root. This is equivalent to the selection operator:
```
{
  "foo": false,
  "bar": {
    "x": 0.0,
    "y": 0.0
  }
}
```
Possible crossover result where crossover stops at `bar`. `foo` is copied from individual 1 and `bar` is copied from individual 2:
```
{
  "foo": false,
  "bar": {
    "x": 1.0,
    "y": 1.0
  }
}
```
Possible crossover result where crossover recurses down to the leaves:
```
{
  "foo": true,
  "bar": {
    "x": 0.0,
    "y": 1.0
  }
}
```


## Mutation
Recurse into the children.