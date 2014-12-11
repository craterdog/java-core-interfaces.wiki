This page provides simple coding examples for each of the core interfaces:
 * [Composite](#composite)
 * [Sequential](#sequential)

#### Composite
Here is some simple example code implementing parts of the `Composite` interface:
```java
    @Override
    public String toString() {
        logger.entry();
        String string = toString("");
        logger.exit(string);
        return string;
    }

    @Override
    public String toString(String indentation) {
        logger.entry(indentation);
        String string = "[]";  // empty collection

        // check for an empty collection
        if (!isEmpty()) {
            // start formatting the collection
            String nextIndentation = indentation + "    ";
            StringBuilder builder = new StringBuilder();
            builder.append("[");
            builder.append("\n");
            builder.append(indentation);

            // format each element in the collection
            Iterator<E> iterator = iterator();
            do {
                E element = iterator.nextElement();
                Composite composite = element instanceof Composite ? (Composite) element : null;
                if (composite != null) {
                    builder.append(composite.toString(nextIndentation));
                } else {
                    builder.append(element.toString());
                }
                if (iterator.hasNext()) {
                    builder.append(",");
                    builder.append("\n");
                    builder.append(indentation);
                }
            } while (iterator.hasNext());

            // finish formatting the collection
            builder.append("\n");
            builder.append(indentation);
            builder.append("]");
            string = builder.toString();
        }

        logger.exit(string);
        return string;
    }
```

#### Sequential
Here is some simple example code implementing parts of the `Sequential<E>` interface:
```java
    @Override
    public boolean isEmpty() {
        logger.entry();
        boolean result = getNumberOfElements() == 0;
        logger.exit(result);
        return result;
    }

    @SuppressWarnings("unchecked")
    @Override
    public E[] toArray() {
        logger.entry();
        E[] array = (E[]) new Object[0];  // OK to use type Object array since it is empty
        int size = this.getNumberOfElements();
        if (size > 0) {
            // Requires a TOTAL HACK since we cannot instantiate a parameterized array explicitly!
            Iterator<E> iterator = createDefaultIterator();
            E template = iterator.getNextElement();  // we know there must be at least one element
            array = (E[]) Array.newInstance(template.getClass(), size);
            array[0] = template;  // copy in the first element
            for (int index = 1; index < size; index++) {
                array[index] = iterator.getNextElement();  // copy the rest of the elements
            }
        }
        logger.exit(array);
        return array;
    }
```
