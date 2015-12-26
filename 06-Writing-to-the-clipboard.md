[:arrow_left:](https://github.com/agilesteel/spells/wiki/05-Staying-on-the-current-line) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/07-Measuring-the-execution-time)

In the [ClipboardModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FClipboardModule.scala) spells defines the object `Clipboard`, which defines the methods `readString: Try[String]` and `writeString(content: String): Try[Unit]` respectively:

```scala
scala> Clipboard.writeString("Hello World!")
res0: scala.util.Try[Unit] = Success(())

scala> Clipboard.readString
res1: scala.util.Try[String] = Success(Hello World!)
```

[:arrow_left:](https://github.com/agilesteel/spells/wiki/05-Staying-on-the-current-line) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/07-Measuring-the-execution-time)