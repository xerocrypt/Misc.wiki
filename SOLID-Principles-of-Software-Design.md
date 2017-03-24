Most of the code here follows the SOLID principles of software design.


## Single responsibility principle
Robert C. Martin explains this principle with the statement: 'A class should have only one reason to change.'. What it actually means is that each module or function should have only one specific responsibility, and it should be encapsulated.

An ideal program is designed so that every function or method does something very specific, and we avoid creating a function that does multiple things. This is one of the ways to make code more readable. A class should perform one function type only.


## Open/closed principle
Basically means it should be possible to modify or extend the behaviour of a module without changing its source code. If a module is 'open' it could be extended to accommodate additional data structures. If the module is 'closed' it has a stable and defined behaviour. Modules 'should be open for extension but closed for modification', as the Wikipedia entry states. The following rules are also stated:

* A module is considered open if it can be extended.
* A module is closed if it's available to use by other modules, and has a well-defined and stable description.

Basically this expands on the principle of single responsibility, the two being a guide to the proper design of a module. It should be possible to create multiple instances of a 'closed' module as an abstract base class.

## Liskov substitution principle
This principle is essentially all about base classes and derived classes. A way to make code reusable, so the programmer isn't creating the same function multiple times. Instead, the programmer uses instances of a base class where needed.
 
'_if S is a subtype of T, then objects of type T in a program may be replaced with objects of type S without altering any of the desirable properties of that program_'.
 
Another general rule is derived classes shouldn't throw exceptions if their base classes don't. This is about being able to substitute a base class for a derived class, without modifying the base class. There should be no change in the program's behaviour is a base class is swapped for a derived class.


## Interface segregation principle

## Dependency inversion principle