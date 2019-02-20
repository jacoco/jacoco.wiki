> **This page discusses a not yet available feature!**

## Description

Scala allows so called _mixin-class composition_. For technical reasons the methods from the mixin-class are copied into the target class.

## Filtering

Methods from mixin-classes are completely removed.

## Source Example

    class A extends B with C

## Bytecode Pattern

The methods of mixin-classes do have the same line number as a constructor.

[@dragos](https://github.com/dragos): Each mixin forwarder method always forwards to a synthetic static method in a class ending with `$class`. See [this class](https://github.com/scala-ide/scala-ide/blob/master/org.scala-ide.sdt.debug/src/scala/tools/eclipse/debug/model/MethodClassifier.scala) in the Scala IDE debugger code for how to classify different Scala synthetic methods. The interesting method is [isForwarderBytecode](https://github.com/scala-ide/scala-ide/blob/master/org.scala-ide.sdt.debug/src/scala/tools/eclipse/debug/model/MethodClassifier.scala#L82).

⚠️ [@Godin](https://github.com/Godin): line numbers are not totally reliable, because their generation can be disabled, which will lead to inconsistency between reports created with and without debug information.