### Release 3.7 (August 2016)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-core-interfaces%7C3.7%7Cjar)
 * [Java Docs](http://craterdog.github.io/java-core-interfaces/3.7/index.html)

#### Summary of Changes
 * Relaxed the final constraint on the Iterator.remove() method so that ListIterator can implement it.
 * Added an emptyCopy() method to the Sequential interface so abstract methods have a way to create new concrete empty copies of themselves.
 * Changed Composite from an interface into an abstract class and had it define the copy() method.

### Release 3.6 (November 2015)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-core-interfaces%7C3.6%7Cjar)
 * [Java Docs](http://craterdog.github.io/java-core-interfaces/3.6/index.html)

#### Summary of Changes
 * Updated parent pom dependencies to version 3.17.

### Release 3.5 (September 2015)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-core-interfaces%7C3.5%7Cjar)
 * [Java Docs](http://craterdog.github.io/java-core-interfaces/3.5/index.html)

#### Summary of Changes
 * Added a `Primitive` abstract class that can be used to jump-start primitive immutable classes.
 * Moved the `Iterator` and `Manipulator` abstract classes from the _java-collection-framework_ to this project and more tightly integrated them with the `Sequential` interface.
 * Added a default implementation for the iterator() method to the `Sequential` interface.

### Release 3.3 (August 2015)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-core-interfaces%7C3.3%7Cjar)
 * [Java Docs](http://craterdog.github.io/java-core-interfaces/3.3/index.html)

#### Summary of Changes
 * Updated the `pom.xml` file to depend on the latest version (3.12) of the parent poms.
 * Added a default implementation of the isEmpty() method in the Sequential interface.

### Release 3.2 (January 2015)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-core-interfaces%7C3.2%7Cjar)
 * [Java Docs](http://craterdog.github.io/java-core-interfaces/3.2/index.html)

#### Summary of Changes
The only change made for this release was to update the `pom.xml` file to depend on the latest version (3.9) of the parent poms.

### Release 3.1 (December 2014)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-core-interfaces%7C3.1%7Cjar)
 * [Java Docs](http://craterdog.github.io/java-core-interfaces/3.1/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-core-interfaces/issues?q=milestone%3A%22December+2014%22)

#### Summary of Changes
The interfaces were tweaked slightly to make them easier to read and use. The following summarizes the changes in this release:
 * The `Sequential.toArray(E[] array)` signature was change to return an array rather than having to pass in an array.
 * The `Object.toString()` method signature was added to the `Composite` interface.

### Release 3.0 (October 2014)

#### Quick Links
 * [Artifacts](http://search.maven.org/#artifactdetails%7Ccom.craterdog%7Cjava-core-interfaces%7C3.0%7Cjar)
 * [Java Docs](http://craterdog.github.io/java-core-interfaces/3.0/index.html)

#### Summary of Changes
This is the first stable release of the `java-core-interfaces` project.