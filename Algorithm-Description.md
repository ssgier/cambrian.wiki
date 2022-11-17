# Algorithm Description

This is a very brief high-level description of the cambrian algorithm. Its purpose is to help the user understand the usage of the application.

* Cambrian is a global stochastic black-box optimizer.
* It is implemented as an adaptive genetic algorithm (not described in detail here, one source of information can be found [here](https://en.wikipedia.org/wiki/Genetic_algorithm)).
* The encoding of individuals allows for representation of diverse parameter spaces. It is a tree structure, where each node represents a parameter of a certain type. Some types are recursive.
* Parameter types are defined in another tree structure called a _spec_ and are described in detail in the [Spec Files and Values](https://github.com/ssgier/cambrian/wiki/Spec-Files-and-Values) page. Examples are `real`, `int`, `bool`, `optional`. The terms _individual_ and _value_ are synonyms in this context.
* New individuals are created using operators:
  * Crossover: this operator is applied to the whole population and yields an individual. It is performed on the root node of the _spec_ and works recursively, where the operation on each node behaves differently depending on the type of the node.
  * Selection: This operator is applied to the whole population and yields an individual. It is used as part of the crossover logic. E.g. when the crossover logic reaches a leaf node in the _spec_, it will select an individual from the population stochastically (with preference for fitter individuals) and copy the value at the corresponding node of the selected individual to the new individual. The crossover logic might stop its recursion stochastically at a higher level, in which case a whole sub-tree will be copied from a selected individual.
  * Mutation: This operator is applied to an individual and yields an individual. Similar to the crossover, the logic is recursive and depends on the specific types of the nodes.
  * A new individual is created by first applying the crossover operator to the population, and then the mutation operator to the resulting individual.