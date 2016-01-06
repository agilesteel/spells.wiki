[:arrow_left:](https://github.com/agilesteel/spells/wiki/03-Using-styles) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/05-Staying-on-the-current-line)

In the [StylePrintModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FStylePrintModule.scala) spells shadows\* methods `print` and `println`, originally defined in [scala.Predef](http://www.scala-lang.org/api/current/index.html#scala.Predef$). These methods merely wrap their respective inputs in a call to [styled](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FStylePrintModule.scala#L47) ([read more](https://github.com/agilesteel/spells/wiki/03-Using-styles)) before delegating to [scala.Console](http://www.scala-lang.org/api/current/index.html#scala.Console$), which [scala.Predef](http://www.scala-lang.org/api/current/index.html#scala.Predef$) would have done:

```scala
def println(input: Any = "")(implicit style: AnsiModule#AnsiStyle = AnsiStyle.Reset) = 
  Console.println(styled(input)(style))
```

This allows you to do the following:

```scala
scala> println("yellow " + "green".green + " yellow")(AnsiStyle.Yellow)
yellow green yellow
```

The [StylePrintModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FStylePrintModule.scala) also contains the method `printerr`, which looks like this:

```scala
def printerr(error: Any): Unit = Console.err.println(erred(error))
def erred(error: Any): String = styled(error)(AnsiStyle.Red)
```

\* Every time `print` or `println` are invoked with spells in scope, the ones defined in spells are called instead of the ones defined in [scala.Predef](http://www.scala-lang.org/api/current/index.html#scala.Predef$).

[:arrow_left:](https://github.com/agilesteel/spells/wiki/03-Using-styles) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/05-Staying-on-the-current-line)