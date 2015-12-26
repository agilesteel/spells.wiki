[:arrow_left:](https://github.com/agilesteel/spells/wiki/11-AnyOps) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/Configuration)

In the [XrayModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FXrayModule.scala) spells defines the method `xrayed` which analyses a given expression and produces an instance of `XrayReport`, which implements `CustomRendering` ([read more](https://github.com/agilesteel/spells/wiki/09-Custom-rendering)):

```scala
object Main extends App with spells.Spells {
  println(xrayed(1337).rendered)
}
```

```
-------------------------------------------------------------
                            X-Ray // printed in green
-------------------------------------------------------------
DateTime | Saturday, December 26, 2015 17:00:49.059 +0100 CET
Duration | 27856 nanoseconds
Location | Main$.delayedEndpoint$Main$1(Main.scala:2)
HashCode | 1337
Thread   | Thread[run-main-1,5,run-main-group-1]
Class    | java.lang.Integer
Type     | Int
-------------------------------------------------------------
Value    | 1337 // printed in magenta
-------------------------------------------------------------
```

The implementation of `xrayed` is fairly straightforward. The rendering of the `XrayReport`, on the other hand requires further documentation:
* the value of the expression is rendered using its respective `CustomRendering` implementation if there is a respective [view](http://docs.scala-lang.org/tutorials/FAQ/context-and-view-bounds.html) in scope
* if type == class, the class is omitted
* the location (the `StackTraceElement`) is clickable in an IDE
* many things, like styles, visibility of keys or short (still clickable!) `StackTraceElement`s are configurable ([read more](https://github.com/agilesteel/spells/wiki/Configuration))
* it is possible to add your own content to an `XrayReport` by calling `withAdditionalContent` on it, which creates another instance of the `XrayReport`

Since `xrayed` uses [TypeTags](http://docs.scala-lang.org/overviews/reflection/typetags-manifests.html) it is fairly easy to construct a situation where a `TypeTag` is not in scope and thus `xrayed` will not compile:

```scala
scala> def method[T](value: T): spells.XrayModule#XrayReport[T] = xrayed(value)
<console>:20: error: No TypeTag available for T
Error occurred in an application involving default arguments.
       def method[T](value: T): spells.XrayModule#XrayReport[T] = xrayed(value)
                                                                        ^
```

In this case either ask the compiler to provide a `TypeTag` or use `xrayedWeak` instead:

```scala
scala> import scala.reflect.runtime.universe._
import scala.reflect.runtime.universe._

scala> def method[T: TypeTag](value: T): spells.XrayModule#XrayReport[T] = xrayed(value)
method: [T](value: T)(implicit evidence$1: reflect.runtime.universe.TypeTag[T])spells.XrayModule#XrayReport[T]
```

```scala
scala> def method[T](value: T): spells.XrayModule#XrayReport[T] = xrayedWeak(value)
method: [T](value: T)spells.XrayModule#XrayReport[T]
```

:fire: `xray` is haunted by [this issue](https://issues.scala-lang.org/browse/SI-8541), which I have yet to reproduce and either fix of work around.

### Xray DSL

The `xrayed` method by itself was designed to be useful primarily for library authors who would wrap it in a nice DSL and make it convenient to use for everyone else. In fact, if you are not considering to write a library around spells you will most likely never see calls to `xrayed`. You will see calls to `xray` instead. The simplified signature for `xray` looks like this:

```scala
implicit class Xray[T] {
  def xray(expression: => T): T = ...
}
```

This means, that `xray` can be called on any expression and it will simply be evaluated. Put a `T` in and a `T` comes out, pretty much like `identity`. You may thus dissect your expressions with `xray` and your code will still compile and have the same semantics!  What `xray` does behind the scenes is side effecting the `XrayReport` (by default it just prints the rendered version of it to the console):

```scala
object Main extends App with spells.Spells {
  import scala.concurrent.duration._

  val result: Map[Int, Duration] = (59 to 61).xray.map(i => i -> i.minutes).xray.toMap.xray
}
``` 

```
----------------------------------------------------------------------
                                X-Ray
----------------------------------------------------------------------
DateTime | Saturday, December 26, 2015 18:58:31.911 +0100 CET
Duration | 47649 nanoseconds
Location | Main$$anonfun$1$$anonfun$2.apply(Main.scala:4)
HashCode | 759605598
Thread   | Thread[run-main-4,5,run-main-group-4]
Class    | scala.collection.immutable.Range$Inclusive
Type     | scala.collection.immutable.Range.Inclusive
----------------------------------------------------------------------
Value    | scala.collection.immutable.IndexedSeq[Int] with 3 elements:
         |
         | 0 | 59
         | 1 | 60
         | 2 | 61
----------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------
                                                      X-Ray
------------------------------------------------------------------------------------------------------------------
DateTime | Saturday, December 26, 2015 18:58:31.910 +0100 CET
Duration | 112 milliseconds 464814 nanoseconds
Location | Main$$anonfun$1.apply(Main.scala:4)
HashCode | -117024892
Thread   | Thread[run-main-4,5,run-main-group-4]
Class    | scala.collection.immutable.Vector
Type     | scala.collection.immutable.IndexedSeq[(Int, scala.concurrent.duration.FiniteDuration)]
------------------------------------------------------------------------------------------------------------------
Value    | scala.collection.immutable.IndexedSeq[(Int, scala.concurrent.duration.FiniteDuration)] with 3 elements:
         |
         | 0 | 59 -> 59 minutes
         | 1 | 60 -> 1 hour
         | 2 | 61 -> 1 hour 1 minute
------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------
                                                 X-Ray
--------------------------------------------------------------------------------------------------------
DateTime | Saturday, December 26, 2015 18:58:31.909 +0100 CET
Duration | 206 milliseconds 724284 nanoseconds
Location | Main$.delayedEndpoint$Main$1(Main.scala:4)
HashCode | 1017960902
Thread   | Thread[run-main-4,5,run-main-group-4]
Class    | scala.collection.immutable.Map$Map3
Type     | scala.collection.immutable.Map[Int,scala.concurrent.duration.FiniteDuration]
--------------------------------------------------------------------------------------------------------
Value    | scala.collection.immutable.Map[Int,scala.concurrent.duration.FiniteDuration] with 3 elements:
         |
         | 0 | 59 -> 59 minutes
         | 1 | 60 -> 1 hour
         | 2 | 61 -> 1 hour 1 minute
--------------------------------------------------------------------------------------------------------
```

[:arrow_left:](https://github.com/agilesteel/spells/wiki/11-AnyOps) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/Configuration)