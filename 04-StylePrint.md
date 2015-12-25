In the [StylePrintModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FStylePrintModule.scala) spells shadows\* methods `print`, `println` originally defined in [scala.Predef](http://www.scala-lang.org/api/current/index.html#scala.Predef$). These methods merely wrap their respective inputs in a call to `styled` ([read more](https://github.com/agilesteel/spells/wiki/03-Using-styles)) before delegating to [scala.Console](http://www.scala-lang.org/api/current/index.html#scala.Console$):

```scala
final def println(input: Any = "")(implicit style: AnsiModule#AnsiStyle = AnsiStyle.Reset): Unit = {
  Console.println(styled(input)(style))
}
```

This allows you to do the following:

```scala
scala> println("yellow " + "green".green + " yellow")(AnsiStyle.Yellow)
yellow green yellow
```

Spells also defines the method `printerr`, which looks like this:

```scala
final def printerr(error: Any): Unit = {
  Console.err.println(erred(error))
}

final def erred(error: Any): String = styled(error)(AnsiStyle.Red)
```

\* Every time you call `print` or `println` the ones defined in spells are called instead of the ones in defined in the standard library.