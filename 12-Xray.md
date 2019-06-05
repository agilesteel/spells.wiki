[:arrow_left:](https://github.com/agilesteel/spells/wiki/11-AnyOps) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/13-ThrowableOps)

In the [XrayModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FXrayModule.scala) spells defines the method `xrayed`, which analyses a given expression and produces an instance of `XrayReport`, which implements `CustomRendering` ([read more](https://github.com/agilesteel/spells/wiki/09-Custom-rendering)):

```scala
object Main extends App with spells.Spells {
  println(xrayed(1337).rendered)
}
```

```
─────────────────────────────────────────────────────────────
                             Xray // printed in green
─────────┬───────────────────────────────────────────────────
DateTime │ Saturday, December 26, 2015 17:00:49.059 +0100 CET
Duration │ 27856 nanoseconds
Location │ Main$.delayedEndpoint$Main$1(Main.scala:2)
HashCode │ 1337
Thread   │ Thread[run-main-1,5,run-main-group-1]
Class    │ java.lang.Integer
Type     │ Int
─────────┼───────────────────────────────────────────────────
Value    │ 1337 // printed in magenta
─────────┴───────────────────────────────────────────────────
```

The implementation of `xrayed` is fairly straightforward. The rendering of the `XrayReport`, on the other hand, requires further documentation:
* the value of the expression is rendered using its respective `CustomRendering` implementation if there is a respective [view](http://docs.scala-lang.org/tutorials/FAQ/context-and-view-bounds.html) in scope
* if type == class, the class is omitted
* the location (the `StackTraceElement`) is clickable in an IDE
* many things, like styles, visibility of keys or short `StackTraceElement`s are [configurable](https://github.com/agilesteel/spells/wiki/Configuration)
* it is possible to add your own content to an `XrayReport` by calling `withAdditionalContent` on it, which creates another instance of the `XrayReport`
* the lines are wrapped at a [configurable](https://github.com/agilesteel/spells/wiki/Configuration) width
* the leftovers of the available width are passed as an argument to the underlying `CustomRendering` so that it can take advantage of it ([see example](https://github.com/agilesteel/spells/blob/master/src/main/scala/spells/TraversableOpsModule.scala))

Since `xrayed` uses [TypeTags](http://docs.scala-lang.org/overviews/reflection/typetags-manifests.html) it is fairly easy to construct a situation where a `TypeTag` is not in scope and thus `xrayed` will not compile:

```scala
scala> def method[T](value: T): spells.XrayModule#XrayReport[T] = xrayed(value)
<console>:20: error: No TypeTag available for T
Error occurred in an application involving default arguments.
       def method[T](value: T): spells.XrayModule#XrayReport[T] = xrayed(value)
                                                                        ^
```

In this case either use `xrayedWeak` instead or ask the compiler to provide a `TypeTag`:

```scala
scala> def method[T](value: T): spells.XrayModule#XrayReport[T] = xrayedWeak(value)
method: [T](value: T)spells.XrayModule#XrayReport[T]
```

```scala
scala> import scala.reflect.runtime.universe._
import scala.reflect.runtime.universe._

scala> def method[T: TypeTag](value: T): spells.XrayModule#XrayReport[T] = xrayed(value)
method: [T](value: T)(implicit evidence$1: reflect.runtime.universe.TypeTag[T])spells.XrayModule#XrayReport[T]
```

:fire: `xrayed` is haunted by [this issue](https://issues.scala-lang.org/browse/SI-8541). Use `xrayedWeak` as a workaround.

This is how spells obtains the location btw (use `.rendered` in conjunction with the [configuration](https://github.com/agilesteel/spells/wiki/Configuration) to get a short `StackTraceElement`):
```scala
1 │ object Main extends App with spells.Spells {
2 │   println(currentLineStackTraceElement)
3 │ }
```

```
Main$.delayedEndpoint$Main$1(Main.scala:2)
```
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

  val before: Map[Int, Duration] = (23 to 25)     .map(i => i -> i.hours)     .toMap
  val after:  Map[Int, Duration] = (23 to 25).xray.map(i => i -> i.hours).xray.toMap.xray
}
``` 

```
──────────────────────────────────────────────────────────────────────
                                 Xray
─────────┬────────────────────────────────────────────────────────────
DateTime │ Saturday, December 26, 2015 19:02:30.973 +0100 CET
Duration │ 39218 nanoseconds
Location │ Main$$anonfun$1$$anonfun$2.apply(Main.scala:4)
HashCode │ 1277613390
Thread   │ Thread[run-main-5,5,run-main-group-5]
Class    │ scala.collection.immutable.Range$Inclusive
Type     │ scala.collection.immutable.Range.Inclusive
─────────┼────────────────────────────────────────────────────────────
Value    │ scala.collection.immutable.IndexedSeq[Int] with 3 elements:
         │
         │ 0 │ 23
         │ 1 │ 24
         │ 2 │ 25
─────────┴────────────────────────────────────────────────────────────
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
                                                       Xray
─────────┬────────────────────────────────────────────────────────────────────────────────────────────────────────
DateTime │ Saturday, December 26, 2015 19:02:30.972 +0100 CET
Duration │ 80 milliseconds 77850 nanoseconds
Location │ Main$$anonfun$1.apply(Main.scala:4)
HashCode │ 883412118
Thread   │ Thread[run-main-5,5,run-main-group-5]
Class    │ scala.collection.immutable.Vector
Type     │ scala.collection.immutable.IndexedSeq[(Int, scala.concurrent.duration.FiniteDuration)]
─────────┼────────────────────────────────────────────────────────────────────────────────────────────────────────
Value    │ scala.collection.immutable.IndexedSeq[(Int, scala.concurrent.duration.FiniteDuration)] with 3 elements:
         │
         │ 0 │ 23 -> 23 hours
         │ 1 │ 24 -> 1 day
         │ 2 │ 25 -> 1 day 1 hour
─────────┴────────────────────────────────────────────────────────────────────────────────────────────────────────
────────────────────────────────────────────────────────────────────────────────────────────────────────
                                                  Xray
─────────┬──────────────────────────────────────────────────────────────────────────────────────────────
DateTime │ Saturday, December 26, 2015 19:02:30.971 +0100 CET
Duration │ 143 milliseconds 100882 nanoseconds
Location │ Main$.delayedEndpoint$Main$1(Main.scala:4)
HashCode │ 580131331
Thread   │ Thread[run-main-5,5,run-main-group-5]
Class    │ scala.collection.immutable.Map$Map3
Type     │ scala.collection.immutable.Map[Int,scala.concurrent.duration.FiniteDuration]
─────────┼──────────────────────────────────────────────────────────────────────────────────────────────
Value    │ scala.collection.immutable.Map[Int,scala.concurrent.duration.FiniteDuration] with 3 elements:
         │
         │ 0 │ 23 -> 23 hours
         │ 1 │ 24 -> 1 day
         │ 2 │ 25 -> 1 day 1 hour
─────────┴──────────────────────────────────────────────────────────────────────────────────────────────
```

The side effect can be replaced and globally injected:

```scala
object Main extends App with spells.Spells {
  implicit def customXrayMonitor(report: spells.XrayModule#XrayReport[_]): Unit = {
    // store XrayReport to the database here for example

    val additionalContent: Vector[(String, String)] = Vector(
      "Machine" -> java.net.InetAddress.getLocalHost.toString
    )

    println(report.withAdditionalContent(additionalContent).rendered)
  }

  "Hello World!".xray("Look at the 3rd line")
}
```

```
─────────────────────────────────────────────────────────────
                    Look at the 3rd line
─────────┬───────────────────────────────────────────────────
DateTime │ Saturday, December 26, 2015 19:23:41.314 +0100 CET
Duration │ 8064 nanoseconds
Machine  │ ESP/192.168.178.21
Location │ Main$.delayedEndpoint$Main$1(Main.scala:12)
HashCode │ -969099747
Thread   │ Thread[run-main-e,5,run-main-group-e]
Type     │ java.lang.String
─────────┼───────────────────────────────────────────────────
Value    │ Hello World!
─────────┴───────────────────────────────────────────────────
```

### XrayIf

Yet another DSL provided out of the box is `xrayIf`, which controls whether the side effect should be executed or not:

```scala
object Main extends App with spells.Spells {
  def fetchTheAnswer(): Int = {
    Thread.sleep(3000)

    42
  }

  import scala.concurrent.duration._

  println(java.util.Calendar.getInstance.rendered)

  fetchTheAnswer.xrayIf(_.duration < 3.seconds)

  println(java.util.Calendar.getInstance.rendered)

  fetchTheAnswer.xrayIf(_.duration < 4.seconds)

  println(java.util.Calendar.getInstance.rendered)
}
```

```
[info] Running Main
Saturday, December 26, 2015 19:50:54.191 +0100 CET
// No Xray here
Saturday, December 26, 2015 19:50:57.201 +0100 CET
─────────────────────────────────────────────────────────────
                             Xray
─────────┬───────────────────────────────────────────────────
DateTime │ Saturday, December 26, 2015 19:50:57.202 +0100 CET
Duration │ 3 seconds 230912 nanoseconds
Location │ Main$.delayedEndpoint$Main$1(Main.scala:14)
HashCode │ 42
Thread   │ Thread[run-main-1a,5,run-main-group-1a]
Class    │ java.lang.Integer
Type     │ Int
─────────┼───────────────────────────────────────────────────
Value    │ 42
─────────┴───────────────────────────────────────────────────
Saturday, December 26, 2015 19:51:00.231 +0100 CET
```

Note: the expression is evaluated regardless of the condition.

:fire: `xray` is haunted by [this issue](https://issues.scala-lang.org/browse/SI-8541). Use `xrayWeak` as a workaround.

[:arrow_left:](https://github.com/agilesteel/spells/wiki/11-AnyOps) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/13-ThrowableOps)