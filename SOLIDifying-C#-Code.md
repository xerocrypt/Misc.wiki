## Class, Method, Variable and Property Naming


## Single responsibility principle
Robert C. Martin explains this principle with the statement: 'A class should have only one reason to change.'. What it actually means is that each module or function should have only one specific responsibility, and it should be encapsulated.

An ideal program is designed so that every function or method does something very specific, and we avoid creating a function that does multiple things. This is one of the ways to make code more readable. A class should perform one function type only.


## Open/closed principle
Basically means it should be possible to modify or extend the behaviour of a module without changing its source code. If a module is 'open' it could be extended to accommodate additional data structures. If the module is 'closed' it has a stable and defined behaviour. Modules 'should be open for extension but closed for modification', as the Wikipedia entry states. The following rules are also stated:

* A module is considered open if it can be extended.
* A module is closed if it's available to use by other modules, and has a well-defined and stable description.

Basically this expands on the principle of single responsibility, the two being a guide to the proper design of a module. It should be possible to create multiple instances of a 'closed' module as an abstract base class.


![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/extending-apicontroller-base.png)




![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/starting-item-class.png)


![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/base-item-class.png)


![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/item-class-extensions.png)





## Liskov substitution principle
This principle is essentially all about base classes and derived classes. A way to make code reusable, so the programmer isn't creating the same function multiple times. Instead, the programmer uses instances of a base class where needed.
 
'_if S is a subtype of T, then objects of type T in a program may be replaced with objects of type S without altering any of the desirable properties of that program_'.
 
Another general rule is derived classes shouldn't throw exceptions if their base classes don't. This is about being able to substitute a base class for a derived class, without modifying the base class. There should be no change in the program's behaviour is a base class is swapped for a derived class.

`class FileOperations : IRead, IWrite, ISave`

`{`

 `    // All three methods here`

`}`




## Interface segregation principle
Apparently 'many client-specific interfaces are better than one general-purpose interface'. I think it refers to having multiple entry points, each for something specific. If the other principles are followed, it should be more straightforward to trace the code for each entry point and modify it as required. The other idea here is that clients shouldn't have dependencies on components it doesn't use.
 
This principle is applied by breaking down large interfaces into smaller specific ones.
Say, for example, we have a large interface. A problem with that interface could break the interoperability with clients that don't use the affected part of that interface. Conversely, if the interface was broken down into smaller interfaces, the problem would be isolated and would have more limited effects on the clients.

This principle also creates layers of abstraction to reduce dependencies. You could design the software to have interfaces and implementation classes - interfaces describe the intention, and implementation classes perform the intended task.
If this principle is followed, a developer shouldn't need to be concerned with the details of how a feature works, but only with what the feature does. The developer should be able to make use of the function/component purely by its interface. The implementation could also be changed without breaking the software.
This information hiding is referred to as 'encapsulation'.


## Dependency inversion principle
A program should depend upon abstractions instead of depending on concretions. In other words, the program should be dependent on the higher-level stuff instead of the low-level components. It's easy to see why.
Everything should be determined on what the abstractions specify the program should do.
 
In practice this refers to the decoupling or loose coupling of software modules. This is referred to as 'dependency inversion' because it inverts the way people think about object-oriented programming.
Traditionally the higher-level functioning of a program depend on the lower level components that perform tasks. A defect in the lower-level could therefore break the high-level functions. Plus it limits the potential for re-using modules.
One way to solve this is to add a mediation layer (or interface) between the high and low-level components.


![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/helper-before-injection.png)


![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/getdbreader-before-injection.png)


![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/getdbreader-with-interface.png)


![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/helper-with-injection.png)