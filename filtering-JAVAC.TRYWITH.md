> **This page discusses a not yet available feature!**

## Description

Based on source code of javac and practical observations - it generates bytecode that is equivalent to the compilation of source code that is described in [JLS 14.20.3. try-with-resources](http://docs.oracle.com/javase/specs/jls/se8/html/jls-14.html#jls-14.20.3.1)

Note that case of multiple resources looks like multiple nested try-with-resources statements.

javac from JDK 9 EA b160 generates different bytecode than previous versions - see [JDK-7020499](https://bugs.openjdk.java.net/browse/JDK-7020499)

## Filtering

## Source Example

## Bytecode Pattern
