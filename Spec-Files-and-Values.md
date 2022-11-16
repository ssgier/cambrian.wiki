# Spec Files And Values

A spec is a file containing YAML written by the user. It defines the parameter space of the problem. The content of the YAML is a mapping where the keys are the parameter names and the values are nested mappings containing attributes defining the type of the parameter. For instance, the following content defines a parameter space with a floating point parameter named `x` and a boolean parameter named `y`:
```
x:
    type: real
    init: 1.0
    scale: 0.1
y:
    type: bool
    init: false
```
The `init` attribute defines the initial guess and `scale` represents the order of magnitude by which the parameter is mutated. Cambrian will use the spec to generate values which are then fed to the objective function program in JSON format. An example of a legal value with respect to the above spec would be:

```
{"x":0.1234,"y":true}
```

Each parameter must have one of the following types:

* `real`
* `int`
* `bool`
* `sub`
* `anon map`
* `variant`
* `enum`
* `optional`
* `const`

### Some basic information on types:

* Each type has 0 or more attributes (e.g. `scale`).
* Some attributes are mandatory and others are optional.
* Types can be divided into two groups:
  * leaf types: `real`, `int`, `bool`, `enum`, `const`
  * recursive types: `sub`, `anon map`, `variant`, `optional`
* Each type has its own mutation behavior
* Recursive types each have their own crossover behavior

Below are links to the detailed explanations of each type, listing all corresponding attributes and describing the crossover (where applicable) and mutation logic. Each explanation will also contain examples for how a spec and a corresponding value might look like, and how the results of crossover and mutation might look like.


* [`real`](https://github.com/ssgier/cambrian/wiki/The-Real-Type)
