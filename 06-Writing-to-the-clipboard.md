In the [ClipboardModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FClipboardModule.scala) spells defines the object `Clipboard`, which defines methods `def readString: Try[String]` and `writeString(content: String): Try[Unit]` respectively, which read and write to the clipboard:

```scala
scala> Clipboard.writeString("Hello World!")
res0: scala.util.Try[Unit] = Success(())

scala> Clipboard.readString
res1: scala.util.Try[String] = Success(Hello World!)
```