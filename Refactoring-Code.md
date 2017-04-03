This is a term for restructuring code without affecting its behaviour, in order to make source more readable, consistent and maintainable. This can involve the renaming and re-arranging of code. A number of refactoring options are available in Visual Studio under the '_EDIT' -- 'Refactor_' menu:

* Extract Method
* Rename
* Encapsulate Field
* Extract Interface
* Remove Parameters
* Reorder Parameters

## Renaming
To intelligently rename an object within the code. This option often appears automatically when renaming a class in Visual Studio anyway, to ensure all instances of that name are updated accordingly.


## Field Encapsulation
Instead of accessing fields directly, methods (commonly named 'get' and 'set') are created for reading and writing to the fields. Typically a field is set as private, while the method accessing it is public. Using this technique, a programmer could limit the actions performed on the field.


## Method Extraction


## Abstract Class and Interface Conversion, or Extract Interface
Creates a new source file containing interface, populated with selected public members. This is useful if multiple classes have a set of members in common.


## Remove Parameters
Remove parameter from method and its declaration.


## Reorder Parameters


## ReSharper
Third-party refactoring tool released by JetBrains. Can be installed in Visual Studio under 'Extensions and Updates'.


## References
JETBRAINS. 2017. _ReSharper: Visual Studio Extension for .NET Developers_. [WWW]. [http://www.jetbrains.com/resharper/](http://www.jetbrains.com/resharper/). April 2017.


LOWY, JUVAL. 2004. Code Magazine. Issue 2004: January/February. _C#2.0 Code Refactoring_. [WWW]. [http://www.codemag.com/Article/0401071](http://www.codemag.com/Article/0401071). April 2017.


MICROSOFT. 2015. Developer Network. _Refactoring (C#)_. [WWW]. [https://msdn.microsoft.com/en-us/library/719exd8s.aspx](https://msdn.microsoft.com/en-us/library/719exd8s.aspx). April 2017.