[:arrow_left:](https://github.com/agilesteel/spells/wiki/01-Getting-started) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/03-Using-styles)

Spells started as a tiny util library, which was concentrating on [ANSI escape code](https://en.wikipedia.org/wiki/ANSI_escape_code)s, which is why they are used all over the library and treated as first class citizens. In fact, the bigger part of spells provides utilities for the terminal. Spells is thus rather useful at devtime instead of in production. The core abstraction is called `AnsiStyle`, defined in the [AnsiModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FAnsiModule.scala). Every String can be converted into an `AnsiStyle` like this:

```scala
scala> "style".toAnsiStyle
res0: spells.AnsiModule#AnsiStyle = stylesample
```

Notice how spells attempts to provide a sample for the given style.

```scala
scala> "\u001b[34m".toAnsiStyle
res0: spells.AnsiModule#AnsiStyle = Blue // printed in blue
```

The `toAnsiStyle` factory understands human readable styles (in capital camel case) as well, like:

```scala
scala> "Red".toAnsiStyle
res0: spells.AnsiModule#AnsiStyle = Red // printed in red

scala> "Untouched".toAnsiStyle
res1: spells.AnsiModule#AnsiStyle = sample // printed in regular terminal color
```

The list of all the ansi escape codes can be found [here](http://ascii-table.com/ansi-escape-sequences.php).
Spells provides a few codes out of the box:

```scala
scala> AnsiStyle.Green
res0: spells.AnsiModule#AnsiStyle = Green // printed in green

scala> AnsiStyle.Random
res1: spells.AnsiModule#AnsiStyle = Yellow // printed in yellow

scala> AnsiStyle.All // each style is printed in its respective color
res2: scala.Vector[spells.AnsiModule#AnsiStyle] = Vector(Black, ..., Yellow)
```

[:arrow_left:](https://github.com/agilesteel/spells/wiki/01-Getting-started) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/03-Using-styles)