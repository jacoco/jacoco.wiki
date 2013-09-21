## Description

Scala allows so called _mixin-class composition_. For technical reasons the methods from the mixin-class are copied into the target class.

## Filtering

Methods from mixin-classes are completely removed.

## Source Example

    class A extends B with C

## Bytecode Pattern

The methods of mixin-classes do have the same line number as a constructor.