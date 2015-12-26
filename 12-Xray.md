[:arrow_left:](https://github.com/agilesteel/spells/wiki/11-AnyOps) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/Configuration)

# Xray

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

# Xray DSL

[:arrow_left:](https://github.com/agilesteel/spells/wiki/11-AnyOps) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/Configuration)