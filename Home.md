Spells started as a util library, which concentrated on [ANSI escape code](https://en.wikipedia.org/wiki/ANSI_escape_code)s. Over time, it evolved into a set of tools that are rather useful at devtime instead of in production, simply due to the fact, that the delivery mechanism remained to be the terminal. Spells is thus easy to [**play around**](https://github.com/agilesteel/spells/wiki/01-Getting-started) with.

### Releases

```scala
libraryDependencies += "com.github.agilesteel" %% "spells" % "2.0.1"
```

### Requirements

* [Java 7](http://java.com/en/download/index.jsp) or greater
* [Scala 2.10](http://www.scala-lang.org/) or greater (Scala 2.12 requires Java 8)
* [SBT 0.13.13](http://www.scala-sbt.org/) or greater if you want to build from source