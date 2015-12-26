[:arrow_left:](https://github.com/agilesteel/spells/wiki/04-Printing-to-the-console) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/06-Writing-to-the-clipboard)

In the [ClearPrintModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FClearPrintModule.scala) spells defines methods `clearPrint` and `clearPrintln`, which erase the characters in the current line and move the carrot to the beginning of the line, before calling `print` or `println` respectively:

```scala
object SpinningWheel {
  import scala.concurrent._

  def show()(implicit ec: ExecutionContext = ExecutionContext.Implicits.global): Unit = {
    if (off) {
      on = true
  
      Future {
        while (on) {
          clearPrint('/'); Thread sleep 500
          clearPrint('-'); Thread sleep 500
          clearPrint('\\'); Thread sleep 500
        }
  
        clearPrintln()
      }
    }
  }
  
  def hide(): Unit = on = false

  @volatile private var on: Boolean = false

  private def off = !on
}
```

[:arrow_left:](https://github.com/agilesteel/spells/wiki/04-Printing-to-the-console) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/06-Writing-to-the-clipboard)