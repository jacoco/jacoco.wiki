## Description

With Java 1.1 class literals have been introduced. With the `class` keyword `java.lang.Class` objects can be easily obtained from types. Internally the Class instance is obtained with the `Class.forName()` method which declares a checked `ClassNotFoundException`. Therefore the compiler generates a try/catch block that wrapps this exception into a `NoClassDefFoundError`. In addition the Class object is cached in a synthetic member which results in two branches. As the class can typically loaded this results in uncovered instructions and an uncovered branch, if the line with the literal is executed only once.

Since Java 5 class types can be directly loaded from `CONSTANT_Class_info` entries of the constant pool, therefore no additional bytecode instructions needs to be generated.

## Filtering

## Source Example

    java.lang.Integer.class

## Bytecode Pattern
