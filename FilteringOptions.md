> ## **This wiki is primarily used by JaCoCo developers to analyze and design new features. For users please see the latest [documentation](http://www.jacoco.org/jacoco/).**

The JaCoCo Analyzer should allow to hook-in filters, that filters synthetic compiler constructs or code, that should not be considered for code coverage. This page is a collection of filters that might be useful.

**Filters implemented in versions starting from 0.8.0 are enabled unconditionally** and take place during generation of report from exec file, therefore tools that directly read exec files and embed JaCoCo for this (such as SonarQube or Jenkins) will provide filtering functionality only after they updated to this version of JaCoCo.

## Filters for Synthetic Compiler Constructs

For technical reasons compilers sometime create additional byte code, that seems to have no relation to the source code. Highlighting such code in coverage reports is confusing and therefore should be filtered out.

### Java

* :white_check_mark: [JAVAC.SYNTHCLASS](filtering-JAVAC.SYNTHCLASS) - synthetic classes - [implemented in 0.8.2](https://github.com/jacoco/jacoco/pull/668)
* :white_check_mark: [JAVAC.SYNTHMETH](filtering-JAVAC.SYNTHMETH) - synthetic methods - implemented
* [JAVAC.CLASS](filtering-JAVAC.CLASS) - try/catch blocks for class literals (<= Java 1.4)
* :white_check_mark: [JAVAC.SYNC](filtering-JAVAC.SYNC) - release lock code in synchronized statements - [implemented in 0.8.0](https://github.com/jacoco/jacoco/pull/501)
* :white_check_mark: [JAVAC.FINALLY](filtering-JAVAC.FINALLY) - finally block emitted multiple times - [implemented in 0.8.0](https://github.com/jacoco/jacoco/pull/604), [previous WiP](https://github.com/jacoco/jacoco/pull/521)
* :white_check_mark: [JAVAC.ENUM](filtering-JAVAC.ENUM) - static methods and initializer generated for `enum` types - [implemented in 0.8.0](https://github.com/jacoco/jacoco/pull/491)
* :white_check_mark: [JAVAC.ASSERT](filtering-JAVAC.ASSERT) - branches created for `assert` statement - [implemented in 0.8.8](https://github.com/jacoco/jacoco/pull/1196)
* :white_check_mark: [JAVAC.TRYWITH](filtering-JAVAC.TRYWITH) - extra exception handlers installed to close resources in try-with-resources statements
  * [implemented in 0.8.0, except of some corner cases](https://github.com/jacoco/jacoco/pull/500)
  * [ToDo improvement](https://github.com/jacoco/jacoco/issues/1662)
* :white_check_mark: [JAVAC.STRINGSWITCH](filtering-JAVAC.STRINGSWITCH) - extra branches for `String` in `switch` due to implementation with `hashCode` and `equals` comparison
  * [implemented for javac in 0.8.0](https://github.com/jacoco/jacoco/pull/596)
  * [improved in 0.8.2](https://github.com/jacoco/jacoco/pull/730)
  * [implemented for ECJ in 0.8.2](https://github.com/jacoco/jacoco/pull/735), [previous WiP for ECJ](https://github.com/jacoco/jacoco/pull/496)
  * [WiP](https://github.com/jacoco/jacoco/pull/1813)
  * [WiP update](https://github.com/jacoco/jacoco/issues/2011) because of bug in javac version from 24 to 26, which is fixed by [JDK-8372635](https://bugs.openjdk.org/browse/JDK-8372635)
* :white_check_mark: empty constructor without parameters in `enum`s - [implemented in 0.8.1](https://github.com/jacoco/jacoco/pull/649)
* [JAVAC.NOT](filtering-JAVAC.NOT) - branches created by the logical complement operator (`!`) on boolean values
* :white_check_mark: [exhaustive switch-expression (Java 14 JEP 361)](https://github.com/jacoco/jacoco/issues/771) - [implemented in 0.8.11](https://github.com/jacoco/jacoco/pull/1472)
* :white_check_mark: [records (Java 16 JEP 395)](https://openjdk.java.net/jeps/395)
  * `toString`, `hashCode` and `equals` - [implemented in 0.8.6](https://github.com/jacoco/jacoco/issues/990)
  * accessors - [implemented in 0.8.9](https://github.com/jacoco/jacoco/pull/1393)
* :white_check_mark: [record patterns (Java 21 JEP 440)](https://openjdk.org/jeps/440)
  * [implemented in 0.8.11](https://github.com/jacoco/jacoco/pull/1473)
  * [ToDo improve](https://github.com/jacoco/jacoco/pull/2184) for nested record patterns
* [ToDo](https://github.com/jacoco/jacoco/issues/1999) [unnamed patterns (Java 22 JEP 456)](https://openjdk.org/jeps/456)
* [primitive types in patterns (Java 27 preview feature)](https://openjdk.org/jeps/455) - [WiP in 0.8.15](https://github.com/jacoco/jacoco/pull/2005)

### Kotlin

* :white_check_mark: methods without line numbers, e.g. `equals` and `hashCode` in `data class`es - [implemented in 0.8.2](https://github.com/jacoco/jacoco/pull/689)
* [KOTLIN.PROPERTIES](filtering-KOTLIN.PROPERTIES) - generated getters and setters
* :white_check_mark: [`lateinit` initialized checks](filtering-KOTLIN.LATEINIT)
  * [implemented in 0.8.2](https://github.com/jacoco/jacoco/pull/707)
  * [updated in 0.8.7](https://github.com/jacoco/jacoco/pull/1166) for Kotlin 1.5.0
  * [updated in 0.8.12](https://github.com/jacoco/jacoco/pull/1568) because of changes in Kotlin compiler [1.5.30](https://github.com/JetBrains/kotlin/commit/81b09ca09f012ed42bb9e90d4b6d802c697c07b6) ([KT-46267](https://youtrack.jetbrains.com/issue/KT-46267)), [1.6.0](https://github.com/JetBrains/kotlin/commit/041773fd2584bc279813361eb7fc11ae84c214fd) and [1.6.20](https://github.com/jetBrains/kotlin/commit/0a67ab54fec635f82e0507cbdd4299ae0dbe71b0)
* :white_check_mark: `when` expressions and statements
  * that list all cases of `sealed` type
    * [implemented in 0.8.2](https://github.com/jacoco/jacoco/pull/721)
    * [fixed for statements in Kotlin compiler 2.0.0](https://github.com/jacoco/jacoco/pull/1791)
    * [WiP improvement for nullable](https://github.com/jacoco/jacoco/pull/1756)
  * that list all cases of `enum`
    * [implemented in 0.8.2](https://github.com/jacoco/jacoco/pull/729)
    * [improved in 0.8.13](https://github.com/jacoco/jacoco/pull/1774) for nullable
    * fixed for statements in Kotlin compiler 2.0.0
    * [WiP improvement in 0.8.17](https://github.com/jacoco/jacoco/pull/2384) for Kotlin 2.5.0 because of [change in compiler](https://github.com/JetBrains/kotlin/commit/d3fba8aebfc39eea10ceba72eac85faee5abd7d0)
  * that list all cases of `Boolean`
    * [WiP](https://github.com/jacoco/jacoco/pull/1756)
  * with `String`
    * [implemented in 0.8.2](https://github.com/jacoco/jacoco/pull/737)
    * [improved in 0.8.7](https://github.com/jacoco/jacoco/issues/1156)
    * [updated in 0.8.7](https://github.com/jacoco/jacoco/pull/1172) for Kotlin 1.5.0 because of [change in compiler](https://github.com/JetBrains/kotlin/commit/f6cf4346502aeb13b67eb275a34b3068d533da05#diff-cb731b8e74d763b1baf22c9169ea3a25fccf100683163cb2fab94294bf88e197R350-R352)
    * [improved in 0.8.13](https://github.com/jacoco/jacoco/pull/1769) for nullable
    * [improved in 0.8.13](https://github.com/jacoco/jacoco/pull/1813) - handling of implicit else clause
    * [improved in 0.8.15](https://github.com/jacoco/jacoco/pull/2098) for Kotlin 1.6.20 because of [change in compiler](https://github.com/jetbrains/kotlin/commit/1c1b9547c1420a502689888211d8ded98956c982)
* :white_check_mark: "unsafe" cast operator (`as`)
  * [implemented in 0.8.3](https://github.com/jacoco/jacoco/pull/761)
  * [updated in 0.8.7](https://github.com/jacoco/jacoco/pull/1143) for Kotlin 1.4.0 because of [KT-22275](https://youtrack.jetbrains.com/issue/KT-22275)
  * [updated in 0.8.7](https://github.com/jacoco/jacoco/pull/1178) for Kotlin 1.5.0
  * [updated in 0.8.8](https://github.com/jacoco/jacoco/pull/1266) for Kotlin 1.6.0 because of [change in compiler](https://github.com/JetBrains/kotlin/commit/041773fd2584bc279813361eb7fc11ae84c214fd#diff-c479e51c961b3189024716a2e505117e50c2f05b630be1ea40ec70304a34f16aR250-R331)
* :white_check_mark: not-null assertion operator (`!!`) - [implemented in 0.8.3](https://github.com/jacoco/jacoco/pull/815)
* :white_check_mark: default arguments
  * in functions should not be filtered out - [implemented in 0.8.3](https://github.com/jacoco/jacoco/pull/774)
  * in constructors should not be filtered out - [implemented in 0.8.5](https://github.com/jacoco/jacoco/pull/888)
  * default arguments in `open` functions - [implemented in 0.8.5](https://github.com/jacoco/jacoco/pull/887)
  * [updated in 0.8.7](https://github.com/jacoco/jacoco/pull/1162) for Kotlin 1.5.0
  * [improved in 0.8.12](https://github.com/jacoco/jacoco/pull/1556) for methods and constructors with more than 32 parameters
  * `@JvmOverloads` - [implemented in 0.8.13](https://github.com/jacoco/jacoco/pull/1768) because of [regression in Kotlin compiler version 2.0](https://youtrack.jetbrains.com/issue/KT-74091)
  * [improved in 0.8.14](https://github.com/jacoco/jacoco/issues/1655) for case when argument number 33 or higher has default value
  * [WiP in 0.8.15](https://github.com/jacoco/jacoco/pull/2082) for `@Composable` functions
* :white_check_mark: `inline` functions
  * [line coverage implemented in 0.8.13](https://github.com/jacoco/jacoco/pull/1670)
  * with `reified` type parameters - [implemented in 0.8.13](https://github.com/jacoco/jacoco/pull/1700)
  * [regression in Kotlin compiler version 2.0 was fixed in 2.2](https://github.com/jacoco/jacoco/issues/1840) - [KT-74617](https://youtrack.jetbrains.com/issue/KT-74617)
  * ToDo branch coverage
* :white_check_mark: inlined instructions
  * [implemented in 0.8.3](https://github.com/jacoco/jacoco/pull/764)
  * [updated in 0.8.7](https://github.com/jacoco/jacoco/pull/1164) for Kotlin 1.5.0 because of [KT-37704](https://youtrack.jetbrains.com/issue/KT-37704)
  * [improved in 0.8.13](https://github.com/jacoco/jacoco/pull/1525)
* :white_check_mark: suspending lambdas
  * [implemented in 0.8.3](https://github.com/jacoco/jacoco/pull/802)
  * [improved in 0.8.3](https://github.com/jacoco/jacoco/pull/803)
  * [updated in 0.8.4](https://github.com/jacoco/jacoco/issues/849) for Kotlin 1.3.30 because of [KT-28015](https://youtrack.jetbrains.com/issue/KT-28015)
  * [updated in 0.8.7](https://github.com/jacoco/jacoco/pull/1149) for Kotlin 1.4.20
  * [updated in 0.8.13](https://github.com/jacoco/jacoco/pull/1283) for Kotlin 1.6.0 because of [change in compiler](https://github.com/jetbrains/kotlin/commit/f4a1e27124f77b2ffca576f7393218373c6ae085)
  * [updated in 0.8.14](https://github.com/jacoco/jacoco/pull/1945) for Kotlin 2.2.0 because of [change in compiler](https://github.com/JetBrains/kotlin/commit/93782ff35da93ddd603dbf0fac208d7a47593eaa)
  * [WiP improvement in 0.8.17](https://github.com/jacoco/jacoco/pull/2385) for Kotlin 2.5.0 because of [change in compiler](https://github.com/JetBrains/kotlin/commit/a1c688e81e04bb7afa4722b3b1546b9e4bfee831)
* :white_check_mark: suspending functions
  * [implemented in 0.8.3](https://github.com/jacoco/jacoco/pull/809)
  * [updated in 0.8.4](https://github.com/jacoco/jacoco/issues/849) for Kotlin 1.3.30 because of [KT-28015](https://youtrack.jetbrains.com/issue/KT-28015)
  * [updated in 0.8.6](https://github.com/jacoco/jacoco/pull/1016) for Kotlin 1.3.60 because of [change in compiler](https://github.com/JetBrains/kotlin/commit/cc06798e2c64f573192ee2300b074fbcf046254c)
  * [updated in 0.8.7](https://github.com/jacoco/jacoco/pull/1174) for Kotlin 1.5.0 because of [change in compiler](https://github.com/JetBrains/kotlin/commit/85b9b5b85f204a141dda7974ccb9e897a8a3e3d2)
  * [improved in 0.8.14](https://github.com/jacoco/jacoco/pull/1871) for suspension points that return inline value class
  * [WiP](https://github.com/jacoco/jacoco/pull/1758) for `inline` functions
  * [WiP](https://github.com/jacoco/jacoco/pull/1875) tail call optimization
* :white_check_mark: inlined invocations of `suspendCoroutineUninterceptedOrReturn` intrinsic - [implemented in 0.8.14](https://github.com/jacoco/jacoco/pull/1929)
* :white_check_mark: `suspend` functions should not be filtered out - [implemented in 0.8.3](https://github.com/jacoco/jacoco/issues/804)
* :white_check_mark: anonymous classes for callable references - [KT-28453](https://youtrack.jetbrains.com/issue/KT-28453) [fixed](https://github.com/jacoco/jacoco/issues/791) in Kotlin 1.3.30
* :white_check_mark: bridge methods not marked as synthetic - [implemented in 0.8.6](https://github.com/jacoco/jacoco/pull/1010)
* :white_check_mark: methods generated for non-overridden non-abstract methods of interfaces
  * [implemented in 0.8.6](https://github.com/jacoco/jacoco/pull/1012)
  * [WiP improvement](https://github.com/jacoco/jacoco/pull/1137)
  * ToDo for Kotlin 1.6.0 because of [change in compiler](https://github.com/JetBrains/kotlin/commit/1c74a86e63eb10c5c0cbeb7d44d435990cb35cc2)
  * [ToDo](https://github.com/jacoco/jacoco/issues/1905) for Kotlin 2.2.0 because of change in compiler
* :white_check_mark: [`Enum.entries`](https://github.com/Kotlin/KEEP/blob/master/proposals/enum-entries.md) - [implemented in 0.8.13](https://github.com/jacoco/jacoco/pull/1625) because of [regression in Kotlin compiler version 2.0](https://youtrack.jetbrains.com/issue/KT-74091)
* :white_check_mark: inline value classes
  * [implemented in 0.8.13](https://github.com/jacoco/jacoco/pull/1475)
  * `@JvmExposeBoxed` - [implemented in 0.8.15](https://github.com/jacoco/jacoco/pull/1944)
* :white_check_mark: `@Composable` functions - [implemented in 0.8.13](https://github.com/jacoco/jacoco/pull/1616)
  * [improved in 0.8.14](https://github.com/jacoco/jacoco/issues/1911) for [pausable composition](https://github.com/JetBrains/kotlin/commit/ee9217f8f0f37967684fbfe4a568c2b3c8707507)
* :white_check_mark: safe call operator (`?.`)
  * implemented in 0.8.13 for ["optimized"](https://github.com/jacoco/jacoco/pull/1810) and ["unoptimized"](https://github.com/jacoco/jacoco/pull/1818) chains
  * [improved in 0.8.14](https://github.com/jacoco/jacoco/pull/1819) for chains that throw exceptions
  * [improved in 0.8.14](https://github.com/jacoco/jacoco/pull/1956) for "unoptimized" chains
  * when followed by elvis operator (`?:`) - [implemented](https://github.com/jacoco/jacoco/pull/1814) and [improved](https://github.com/jacoco/jacoco/pull/1954) in 0.8.14
* :white_check_mark: `@JvmSynthetic`
  * functions - [implemented in 0.8.13](https://github.com/jacoco/jacoco/pull/1700)
  * files - [ToDo](https://github.com/jacoco/jacoco/issues/1846)
* :white_check_mark: `@JvmStatic` - [implemented in 0.8.15](https://github.com/jacoco/jacoco/pull/2097)
* :white_check_mark: `kotlinx.serialization.Serializable` 
  * [implemented](https://github.com/jacoco/jacoco/pull/1885), [fixed](https://github.com/jacoco/jacoco/pull/1970) and [improved](https://github.com/jacoco/jacoco/pull/1971) in 0.8.14
  * [ToDo improvement](https://github.com/jacoco/jacoco/issues/1972) for parameterized types
* [ToDo](https://github.com/jacoco/jacoco/issues/1843) `@JvmMultifileClass`
* ToDo `DeprecationLevel.HIDDEN` and `DeprecationLevel.ERROR`
* Preview [`@IntroducedAt`](https://github.com/Kotlin/KEEP/discussions/431)
* Preview [compile-time constants](https://kotlinlang.org/docs/properties.html#compile-time-constants)
* Preview companion blocks and extensions - [KT-84298](https://youtrack.jetbrains.com/issue/KT-84298)

### Groovy

* :white_check_mark: [GROOVYC.METHODS](filtering-GROOVYC.METHODS) - methods from GroovyObject
* :white_check_mark: annotation `groovy.transform.Generated` was added in [Groovy 2.5.0](https://issues.apache.org/jira/browse/GROOVY-8352) - [Done in 0.8.0](https://github.com/jacoco/jacoco/pull/610) for methods from AST transformations
  * `groovy.lang.Delegate` - [implemented in Groovy 2.5.7](https://issues.apache.org/jira/browse/GROOVY-9051)
  * `groovy.beans.Bindable` - [implemented in Groovy 2.5.7](https://issues.apache.org/jira/browse/GROOVY-9053)
  * `groovy.beans.Vetoable` - [implemented in Groovy 2.5.7](https://issues.apache.org/jira/browse/GROOVY-9052)
  * `groovy.transform.Sortable` - [implemented in Groovy 2.5.7](https://issues.apache.org/jira/browse/GROOVY-9050)
  * `groovy.transform.Immutable` - [implemented in Groovy 2.5.7](https://issues.apache.org/jira/browse/GROOVY-9051)
  * `groovy.transform.AutoClone` - [implemented in Groovy 2.5.7](https://issues.apache.org/jira/browse/GROOVY-9051)
  * `groovy.transform.builder.Builder` - [implemented in Groovy 2.5.8](https://issues.apache.org/jira/browse/GROOVY-9054)
* [dead code generated by Groovy compiler](https://lists.apache.org/thread.html/56a94193dfaa9b5e450155fd89cfae5c742079cf167d4cfc57a769de@%3Cdev.groovy.apache.org%3E) - [GROOVY-9126](https://issues.apache.org/jira/browse/GROOVY-9126)
* :white_check_mark: captured arguments in closures are not annotated with `@Generated` - [GROOVY-9396 fixed in Groovy 3.0.1](https://issues.apache.org/jira/browse/GROOVY-9396)

### Scala

* [SCALAC.MIXIN](filtering-SCALAC.MIXIN) - methods from mixin-classes
* [SCALAC.CASE](filtering-SCALAC.CASE) - synthetic methods from Scala case classes. Like mixin, these appear on the same line number as the constructor. [idea from @retronym]
* :white_check_mark: synthetic methods containing bodies of anonymous functions should not be filtered out - [implemented in 0.8.5](https://github.com/jacoco/jacoco/pull/912)
  * [ToDo](https://github.com/jacoco/jacoco/issues/1432) for Scala 3
* lazy initializers
* `match` with `String`

### Lombok

* :white_check_mark: Methods annotated with `@lombok.Generated` (generated by Lombok getters, setters, equals, hashcode, toString, etc) - [implemented in 0.8.0](https://github.com/jacoco/jacoco/pull/513)

## Filters for Code where Test Execution is Questionable or Impossible by Design

* :white_check_mark: Private empty constructors that do not have arguments - [implemented in 0.8.0](https://github.com/jacoco/jacoco/pull/529)
* [@originalcvk](https://github.com/originalcvk): Empty (non-constructor) methods, whether called or not
* Plain getters and setters
* Blocks that throw `AssertionErrors` - Entire block should be ignored if a condition (`if !assertion throw new AssertionError`)
* For `switch` statements which cover all values of a enum the default branch cannot be covered
  * Godin: wouldn't this require an analysis of an enum class file, which might be unavailable at analysis time?

## Filters Based on Manual Tagging

Filters might parse source code to find lines with with special tags like

    } catch (SomeException e) {
      dohandle(e); // $COVERAGE-IGNORE$
    }

In such a case all blocks overlapping with the tagged line could be ignored.

> As of today JaCoCo core only works on class files, there is no source processing. This would require a major rework of the architecture and adds additional configuration hassles.

### Annotation-Based Filtering

Filtering out methods and classes based on attributes much like [.NET does it](https://msdn.microsoft.com/en-us/library/dd537628.aspx#Anchor_3).

    @ExcludeFromCodeCoverage
    public void someMethodThatShouldNotHaveCoverage() {
      ...
    }

* :white_check_mark: Classes and methods with annotation whose [retention policy is runtime or class](https://docs.oracle.com/javase/7/docs/api/java/lang/annotation/RetentionPolicy.html) and whose simple name contains "Generated" are filtered out during generation of report - [implemented in 0.8.2](https://github.com/jacoco/jacoco/pull/731)

Remark: A `Generated` annotation should only be used for code actually generated by compilers or tools, never for manual exclusion.

## Filters based on excludes configuration

The `excludes` property of the report goals/tasks may interpret the `#` separator to exclude members:

    com.sample.MyEnum#valueOf(String)
    com.sample.MyEnum#valueOf(*)
    com.sample.MyEnum#values()

> As of today the filter parameters have inconsistent semantics. For report generation they apply on files only. See [issue #34](https://github.com/jacoco/jacoco/issues/34). 

# Examples

The following example creates an anonymous class Foo$1 when compiled with JDK 5.0, but does not with ECJ or JDK 6.0. Adding in the constructor also stops creation of the class.

    public class Test {
      private class Foo {
        /* public Foo() {} */
        public void run() {}
      }

      public void execute() {
        new Foo().run();
      }
    }

Godin: what this example demonstrates? To me seems that generated class has no executable lines and also comment is incorrect - name of class is `Test$1` and it is generated by all versions of JDK.

===

Constructor of anonymous classes when compiled with [ECJ 3.12.3](http://repo1.maven.org/maven2/org/eclipse/jdt/ecj/3.12.3/) contains reference to a first line of source code:

    package org.example;
    class Fun {
      void fun() {
        new Object() {
        };
      }
    }

Seems that this was fixed in ECJ 3.14.0

## Pitfalls

The access flags reported by `ClassReader` does not include pseudo access flags that are stored in code attributes. It seems as if the correct access flags are only reported during the visit methods of `ClassVisitor`. To make things more interesting, you only get the right flags for inner classes after visit inner has been called (which happens after visit and visit source).

## Filters based on a SCM changeset

Filtering code coverage only for New and Modified lines on a specific branch can help to determine the coverage of a new feature before merging it on the "main/master/trunk" branch.

## Testing

Testing that filtering doesn't cause analysis failures can be done using [Command Line Interface](https://www.jacoco.org/jacoco/trunk/doc/cli.html):

    find ~/.m2 -type f -name "*.jar" -exec \
        java -jar jacococli.jar report --quiet --classfiles {} \; 
