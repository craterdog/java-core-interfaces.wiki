The following UML diagram shows a high-level overview of the java core interfaces.

![Java Core Interfaces](https://github.com/craterdog/java-core-interfaces/blob/master/docs/images/InterfacesOverview.png)

#### `Composite`
This interface allows all collections to be turned into canonically formatted strings that handle nesting correctly. It defines the following methods:
 * `String toString()`
 * `String toString(String indentation)`

#### `Sequential<E>`
This interface is supported by all collections. It allows them to be cursorily inspected and iterated over. It defines the following methods:
 * `java.util.Iterator<E> iterator()`
 * `boolean isEmpty()`
 * `int getNumberOfElements()`
 * `void toArray(E[] array)`

Note, this interface extends the standard `java.lang.Iterable<E>` interface allowing all collections that implement it to integrate with the Java language constructs that support it.
