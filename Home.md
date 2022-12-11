![Java Core Interfaces](https://github.com/craterdog/java-core-interfaces/raw/master/docs/images/AppleCore.jpg)

# THIS REPOSITORY HAS BEEN ARCHIVED AND IS NO LONGER SUPPORTED

### Java Core Interfaces
This project contains a set of Java core interfaces that can be used to augment the common `java.lang.Object` methods and basic language interfaces.

### Better Formatting with `toString`
The default `toString()` method signature does not provide any way to tell a class how to format a multiline output string. For example, if I want to format a string for a map that contains lists there is no way for the `toString()` method to know how much to indent the nested elements in the lists. By adding an additional `toString(String indentation)` signature, a class can implement a recursive solution that automatically indents each line to the appropriate nesting level.

### A More Complete `Iterable` Interface
The `java.lang.Iterable` interface only allows a collection to provide an iterator with which to iterate over the collections elements. Surprisingly, there is no way to find out how many element are in the collection without iterating through them all. But we can augment that interface with additional methods that allow the size of the collection to be known and also to export the elements of the collection into an array without having to pass in the array or know the concrete type of the elements that make up the collection.

To begin using the _Crater Dog Technologies_™ Java Core Interfaces, follow the links displayed in the sidebar to the right.

