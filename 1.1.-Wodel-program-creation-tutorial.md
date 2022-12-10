# Our first Wodel program

The goal of this tutorial is to implement a small Wodel program and illustrate how to create mutation operators using the Wodel syntax. With that purpose, we will be using this simple [Security Policies ecore meta-model](http://gomezabajo.github.io/Wodel/ecore/SecurityPolicy.ecore).

This is the look of what the Wodel project creator wizard creates:

![Wodel project creator wizard result](http://gomezabajo.github.io/Wodel/images/mutop_tut_01.png)

# Interaction with the Wodel editor code completion assistant

By pressing [ctrl+space] at the left-hand side of the text 'SecurityPolicy', the editor will provide a list with all the classes contained in the Security Policies meta-model that we are using:

![Security Policies classes](http://gomezabajo.github.io/Wodel/images/mutop_tut_02.png)

We can select any of these classes, depending on which of them we would like to use.

# Use of variables

If we include a mutation operator to select or to create an element, and we would like to use that element afterward in the Wodel program, the Wodel DSL provides the functionality to store them in variables. We can use a variable for the object obtained by the mutation operators as follows:

![Wodel variable declaration](http://gomezabajo.github.io/Wodel/images/mutop_tut_03.png)

# Supported mutation primitives

Wodel provides these mutation primitives for object selection/creation/modification/deletion:

* select (sample): selects the given object or a set of objects by using the 'sample' keyword.
* create: creates an object of the given type.
* (deep) clone: can create a shallow clone for the given object or a deep clone by using the 'deep' keyword.
* modify: modifies the given object with the given changes.
* retype: modifies the type of the given object by the given sibling type.
* remove: deletes the given object.

![Wodel mutation primitives to modify objects](http://gomezabajo.github.io/Wodel/images/mutop_tut_04.png)

Along with these mutation primitives for reference creation/modification/deletion:

* create reference.
* modify target reference.
* modify source reference.
* remove reference.

This is just an example to show these mutation primitives, it is not intended to be executed:

![Wodel mutation primitives to modify references](http://gomezabajo.github.io/Wodel/images/mutop_tut_05.png)

# Supported selection strategies

As you may have already noticed, Wodel provides a set of selection strategies fulfilling a conditional clause:

* all: a list with all the elements that satisfy the conditional clause.
* one: a random element that satisfies the conditional clause.
* typed: an element that is of this given type.
* closure: the closure of elements of the given reference.
* other: a different element to the current element at the given reference.
* [variable name]: you can just place the name of a variable in order to apply to it any mutation operator.

![Wodel selection strategies](http://gomezabajo.github.io/Wodel/images/mutop_tut_06.png)

# Conditionals

In order to provide a conditional criterion for the different selection strategies described above, the Wodel DSL provides the keyword 'where' along with the following possibilities:

* self: it refers to the object(s) currently taken by the mutation operator.
* [feature] = [value]: the given feature has the given value.
* [feature] <> [value]: the given feature has a different value from the one given.
* [feature] in [list]: the given feature is in the given list.
* [feature] is typed [type]: the given feature is of the given type.
* [feature] not typed [type]: the given feature is of a different type from the one given.

![Wodel conditional possibilities](http://gomezabajo.github.io/Wodel/images/mutop_tut_07.png)

# Operations to modify the object's features

Wodel provides the functionality to modify the different features of the given object(s) with the keyword 'with' along with the following possibilities:

* [feature] = [value]: sets the feature to the given value.
* [feature] += [value]: adds the given value to the list referenced by the feature.
* [feature] -= [value]: removes the given value from the list referenced by the feature.
* reverse([boolean feature]): reverses the boolean value of the feature.
* swap([feature1, feature2]): swaps the values of the given features.
* unset([feature]): unsets the given feature.

![Wodel modification possibilities](http://gomezabajo.github.io/Wodel/images/mutop_tut_08.png)

# Blocks of mutation operators

We can classify the mutation operators in 'blocks' of mutation operators. This way, Wodel will apply each of the declared blocks independently, as independent mutation operators. This is the easiest way to distinguish each mutation operator. To achieve this functionality, we must include the keyword 'blocks' at the beginning of the mutation operators section in the Wodel program. The following example declares the two mutation operators 'rtt' and 'rer' for the Security Policies meta-model:

![Wodel mutation operators blocks](http://gomezabajo.github.io/Wodel/images/mutop_tut_09.png)

# Acknowledgements

This work has been funded by the Spanish Ministry of Science (RTI2018-095255-B-I00, project "MASSIVE") and the R&D programme of Madrid (P2018/TCS-4314, project "[FORTE](https://antares.sip.ucm.es/forte-cm/)").
