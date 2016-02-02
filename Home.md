Spells started as a tiny util library, which was concentrating on [ANSI escape code](https://en.wikipedia.org/wiki/ANSI_escape_code)s. Over time it evolved into a set of tools that are rather useful at devtime instead of in production, simply due to the fact, that the delivery mechanism for these tools remained to be the terminal. It is thus very easy to [**start playing around**](https://github.com/agilesteel/spells/wiki/01-Getting-started) with it.

### Releases

```scala
resolvers += Resolver.sonatypeRepo("releases") // optional, but quicker

libraryDependencies += "com.github.agilesteel" %% "spells" % "1.6.1"
```

### Snapshots

```scala
resolvers += Resolver.sonatypeRepo("snapshots")

libraryDependencies += "com.github.agilesteel" %% "spells" % "2.0.0-SNAPSHOT"
```

### Requirements

* [Java 7](http://java.com/en/download/index.jsp) or greater
* [SBT 0.13.9](http://www.scala-sbt.org/) or greater if you want to build from source