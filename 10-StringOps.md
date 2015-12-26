In the [StringOpsModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FStringOpsModule.scala) spells defines utilities for `String`s:

```scala
scala> println("Hello World!".wrappedOnSpaces(availableWidthInCharacters = 4))
Hello
World!
```

The default value for `availableWidthInCharacters` can be found in the [reference.conf](https://github.com/agilesteel/spells/blob/master/src/main/resources/reference.conf) file and the [Configuration](https://github.com/agilesteel/spells/wiki/Configuration) page shows how to retrieve it programmatically.

```scala
scala> println("Hello World!".wrappedOnSpaces)
Hello World!
```

```scala
scala> class `One + Two`
defined class One$u0020$plus$u0020Two

scala> println(new (`One + Two`).getClass.getName.toString)
One$u0020$plus$u0020Two

scala> println(new (`One + Two`).getClass.getName.withDecodedScalaSymbols)
One + Two
```
[:arrow_left:](https://github.com/agilesteel/spells/wiki/09-Custom-rendering) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/11-AnyOps)