### Release 3.9 (June 2021)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-core-interfaces~3.9)
 * [Java Docs](https://craterdog.github.io/java-core-interfaces/3.9/index.html)

#### Summary of Changes
The following summarizes the changes in this release:
 * Updated all dependencies to the latest stable versions.
 * No changes to the API or functionality of the package.

### Release 3.8 (August 2016)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-core-interfaces~3.8)
 * [Java Docs](https://craterdog.github.io/java-core-interfaces/3.8/index.html)

#### Summary of Changes
 * Relaxed the final constraint on the `Iterator.remove()` method so that `ListIterator` can implement it.
 * Added an `Atomic` interface to complement the `Composite` interface.
 * Moved the `Primitive` abstract class to the _java-primitive-types_ project.

### Release 3.6 (November 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-core-interfaces~3.6)
 * [Java Docs](https://craterdog.github.io/java-core-interfaces/3.6/index.html)

#### Summary of Changes
 * Updated parent pom dependencies to version 3.17.

### Release 3.5 (September 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-core-interfaces~3.5)
 * [Java Docs](https://craterdog.github.io/java-core-interfaces/3.5/index.html)

#### Summary of Changes
 * Added a `Primitive` abstract class that can be used to jump-start primitive immutable classes.
 * Moved the `Iterator` and `Manipulator` abstract classes from the _java-collection-framework_ to this project and more tightly integrated them with the `Sequential` interface.
 * Added a default implementation for the iterator() method to the `Sequential` interface.

### Release 3.3 (August 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-core-interfaces~3.3)
 * [Java Docs](https://craterdog.github.io/java-core-interfaces/3.3/index.html)

#### Summary of Changes
 * Updated the `pom.xml` file to depend on the latest version (3.12) of the parent poms.
 * Added a default implementation of the isEmpty() method in the Sequential interface.

### Release 3.2 (January 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-core-interfaces~3.2)
 * [Java Docs](https://craterdog.github.io/java-core-interfaces/3.2/index.html)

#### Summary of Changes
The only change made for this release was to update the `pom.xml` file to depend on the latest version (3.9) of the parent poms.

### Release 3.1 (December 2014)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-core-interfaces~3.1)
 * [Java Docs](https://craterdog.github.io/java-core-interfaces/3.1/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-core-interfaces/issues?q=milestone%3A%22December+2014%22)

#### Summary of Changes
The interfaces were tweaked slightly to make them easier to read and use. The following summarizes the changes in this release:
 * The `Sequential.toArray(E[] array)` signature was change to return an array rather than having to pass in an array.
 * The `Object.toString()` method signature was added to the `Composite` interface.

### Release 3.0 (October 2014)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-core-interfaces~3.0)
 * [Java Docs](https://craterdog.github.io/java-core-interfaces/3.0/index.html)

#### Summary of Changes
This is the first stable release of the `java-core-interfaces` project.
