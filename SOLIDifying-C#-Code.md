## Class, Method, Variable and Property Naming
As anyone who's tried to analyse the output of a decompiler would attest, the descriptive naming of objects within the code makes a huge difference to its readability. This principle should also be applied to classes, methods, variables and other objects when creating a program, so the names are descriptive of the objects' purpose and function. This will be important as we refactor code.


## Single or Limited Responsibility Methods
A method or function should do one thing only, and have a single responsibility. Structuring code this way should make it easier to test each unit in isolation (when loose-coupling is applied), and it should be easier to extend or modify the code without inadvertently affecting the overall behaviour of the program.
In an existing project, I'm looking at methods for units of operation that could be extracted out. There is a '_Quick Actions and Refactorings..._' feature in Visual Studio that can do this for us.


## Open/Closed Principle - Maker of Things Visible and Invisible
This SOLID principle states that a unit should be closed to modification but open for extension. The idea behind this is that developers should extend existing units of code, instead of modifying them, when implementing new features.
A good reason for this is  the assumption that a working iteration of the program is dependent on code that already exists, and therefore modifications come with a high risk of introducing defects. Secondly, the practice of extending existing methods helps us to avoid the duplication of code.

What does this mean in practice? Any class that could be re-used should be instantiated as a base class for whatever extends it. Visual Studio already does this by default with commonly-implemented features, such as MVC controllers. Let's look at a WebAPI controller that I've recently refactored:

![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/extending-apicontroller-base.png)

As we can see, _GetLookupDataController_ is a class that's derived from _ApiController_, and everything visible here is really an extension of that base class. Whenever we want to add a new WebAPI controller to the program, we declare the same _ApiController_ instead of duplicating it under a different name.

I can provide an even simpler illustration of this principle at work: In my project I have a data structure called '_Item_', which has three properties:

![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/starting-item-class.png)

What if I anticipated a feature request that involved a larger version of this data structure? In that case, I'd rename the '_Item_' class as '_BaseItem_':

![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/base-item-class.png)

I could then add another class containing the additional properties that extend _BaseItem_:

![](https://github.com/xerocrypt/xerocrypt.github.io/blob/master/articles/images/solid-cs/item-class-extensions.png)

When executed, the software would construct this as a single data structure containing all the properties within the base class and derived class.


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