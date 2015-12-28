[:arrow_left:](https://github.com/agilesteel/spells/wiki/02-ANSI-escape-codes) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/04-Printing-to-the-console)

Spells provides an implicit conversion from `Any` to `AnsiString`, defined in the [AnsiModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FAnsiModule.scala), which in turn provides a method called `in`, which expects an instance of `AnsiModule#AnsiStyle` as its argument
and returns a `String` produced by the `toString` method called on `Any` wrapped in the given style. This means that `in` can be called on any type:

```scala
scala> 1337 in Cyan
res0: String = 1337
```

Spells provides convenience methods out of the box, which call `in` behind the scenes:

```scala
scala> 1337.cyan
res0: String = 1337
```

These tools are very convenient to use, but their convenience comes at a price - the styles override each other:

```scala
scala> "example".green.yellow
res0: String = example // in a terminal this would be yellow
```

This behavior is very unfortunate, because in some cases you do not have control over the value you are about to apply a style to:

```scala
scala> val id = 4711
id: Int = 4711

scala> val message = s"The id: ${id.green} is very important to me."
message: String = The id: 4711 is very important to me. // only 4711 is green

scala> message.cyan // 'message' already contains an ansi code!
res1: String = The id: 4711 is very important to me. // the whole String is cyan now
```

Fortunately spells provides a solution in the form of a method called `styled`:

```scala
scala> styled(message)(Cyan) // the green style is preserved
res2: String = The id: 4711 is very important to me.
```

Note that `styled` has to traverse its input to do the trick, calling it is thus slower than calling `in`.

[:arrow_left:](https://github.com/agilesteel/spells/wiki/02-ANSI-escape-codes) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/04-Printing-to-the-console)