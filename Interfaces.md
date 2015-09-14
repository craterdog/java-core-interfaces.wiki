The following UML diagram shows a high-level overview of the java core interfaces.

![Java Core Interfaces](https://github.com/craterdog/java-core-interfaces/blob/master/docs/images/InterfacesOverview.png)

 For a more detailed view of the model, click [here](https://raw.githubusercontent.com/craterdog/java-core-interfaces/master/docs/images/Interfaces.png).

#### `Primitive<T>`
This parameterized abstract class provides default implementations for most of the canonical `java.lang.Object` methods. It is designed to be the superclass for primitive immutable object classes. It defines the following methods:
 * `String toString()`
 * `boolean equals(Object object)`
 * `int compareTo(T primitive)`
 * `int hashCode()`

#### `Composite`
This interface allows all collections to be turned into canonically formatted strings that handle nesting correctly. It defines the following methods:
 * `String toString()`
 * `String toString(String indentation)`

#### `Sequential<E>`
This interface is supported by all collections. It allows them to be cursorily inspected and iterated over. It defines the following methods:
 * `Iterator<E> createIterator()`
 * `boolean isEmpty()`
 * `int getSize()`
 * `void toArray(E[] array)`

Note, this interface extends the standard `java.lang.Iterable<E>` interface allowing all collections that implement it to integrate with the Java language constructs that support it.

#### `Iterator<E>`
This parameterized abstract class implements the `java.util.Iterator<E>` interface and extends it with a more full featured interface that allows traversing the sequence of elements in either direction and arbitrarily setting the iterator to a specific index in the sequence. It also provides a quick and easy way to determine the size of the sequence. It defines the following methods:
 * `toStart()`
 * `toIndex(int index)` - Note: the index is ordinal based [1..size]
 * `toEnd()`
 * `boolean hasPrevious()`
 * `E getPrevious()`
 * `boolean hasNext()`
 * `E getNext()`

#### `Manipulator<E>`
This parameterized abstract class extends the `Iterator<E>` class providing additional methods that allow elements to be inserted and removed from the sequence using the manipulator directly. It defines the following methods:
 * `insertElement()`
 * `E removePrevious()`
 * `E removeNext()`
