Spells started as a tiny util library, which was concentrating on [ANSI escape code](https://en.wikipedia.org/wiki/ANSI_escape_code)s, which is why they are used all over the library. In fact, the bigger part of spells provdes utilities for the terminal. Spells is thus rather useful at devtime instead of in production. The core abstraction is called `AnsiStyle`, defined in the [AnsiModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FAnsiModule.scala). Every String can be converted into an `AnsiStyle` like this:

```scala
scala> "my awesome style".toAnsiStyle
res0: spells.AnsiModule#AnsiStyle = my awesome stylesample
```

The `toAnsiStyle` factory understands human readable styles (in capital camel case) as well, like:
```scala
scala> "Red".toAnsiStyle // this makes more sense in a terminal, I promise :)
res0: spells.AnsiModule#AnsiStyle = sample
```

Notice how spells attempts to provide a sample of the given style.
The list of all the ansi escape codes can be found [here](http://ascii-table.com/ansi-escape-sequences.php).
Spells provides a few codes out of the box:

```scala
scala> AnsiStyle.Green // this makes more sense in a terminal, I promise :)
res0: spells.AnsiModule#AnsiStyle = sample

scala> AnsiStyle.Random // this makes more sense in a terminal, I promise :)
res1: spells.AnsiModule#AnsiStyle = sample

scala> AnsiStyle.All // this makes more sense in a terminal, I promise :)
res2: scala.Vector[spells.AnsiModule#AnsiStyle] = Vector(sample, ..., sample)
```

[:arrow_left:](https://github.com/agilesteel/spells/wiki/01-Getting-started) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/03-Using-styles)