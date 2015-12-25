In the [MiscModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FMiscModule.scala) spells defines miscellaneous utility methods, which are too small for a distinctive module. Among them is `measureExecutionTime[T](expression: => T): (T, Duration)`:
```scala
scala> def fetchTheAnswer(): Int = {
     |   Thread.sleep(3000)
     |
     |   42
     | }
fetchTheAnswer: ()Int

scala> val (theAnswer, duration) = measureExecutionTime(fetchTheAnswer)
theAnswer: Int = 42
duration: scala.concurrent.duration.Duration = 3000178505 nanoseconds
```

[:arrow_left:](https://github.com/agilesteel/spells/wiki/06-Writing-to-the-clipboard) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/07-Measuring-the-execution-time)