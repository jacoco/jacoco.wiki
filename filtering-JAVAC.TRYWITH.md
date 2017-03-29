> **This page discusses a not yet available feature!**

## Description

Based on source code of javac and practical observations - it generates bytecode that is equivalent to the compilation of source code that is described in [JLS 14.20.3. try-with-resources](http://docs.oracle.com/javase/specs/jls/se8/html/jls-14.html#jls-14.20.3.1)

Note that case of multiple resources looks like multiple nested try-with-resources statements.

javac from JDK 9 EA b160 does the same, but with some optimizations (see [JDK-7020499](https://bugs.openjdk.java.net/browse/JDK-7020499)):
* `null` check for resource is omitted when it is initialized as `new ...`
* when number of copies of closing logic reaches threshold, this logic is extracted into synthetic method `$closeResource` containing calls to methods `addSuppressed` and `close`, `null` check for resource (if present - see above) is done before call of this method

ECJ on the other hand generates "contiguous" block to close all resources and uses single variable `primaryExc`.

In general:
* body block
* closing resources on a non-exceptional path
* `finally` block on a non-exceptional path
* `return` (note that this instruction belongs to a line of original `return` statement, also note that in this case ECJ won't generate `jump`s between blocks that close different resources) or `goto`
* handlers to close resources on exceptional path
* `finally` block on exceptional path and additional handlers for `catch` blocks

## Filtering

## Source Example

## Bytecode Pattern

To close resource on exceptional path javac 7-8 generates
```
ASTORE t
ALOAD t
ASTORE primaryExc
ALOAD t
ATHROW

ASTORE t
ALOAD primaryExc
IFNULL L
ALOAD r
INVOKEINTERFACE close()V
GOTO L
ASTORE t
ALOAD primaryExc
ALOAD t
INVOKEVIRTUAL java/lang/Throwable#addSuppressed(Ljava/lang/Throwable;)V
GOTO L
ALOAD r
INVOKEINTERFACE close()V
ALOAD t
ATHROW
L:
```
