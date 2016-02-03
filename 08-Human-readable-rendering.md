[:arrow_left:](https://github.com/agilesteel/spells/wiki/07-Measuring-the-execution-time) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/09-Custom-rendering)

In the [HumanRenderingModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FHumanRenderingModule.scala) spells defines utilities for rendering measurements in a way which is better suited for the human eye (so far, the only duration is supported):

```scala
scala> 61.render.duration.minutes
res0: String = 1 hour 1 minute
```

Available are: `months`, `days`, `hours`, `minutes`, `seconds`, `milliseconds` and `nanoseconds`.

```scala
scala> 61.render.duration.just.minutes
res1: String = 61 minutes
```

The `just` object also offers: `years` and `weeks`.

[:arrow_left:](https://github.com/agilesteel/spells/wiki/07-Measuring-the-execution-time) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/09-Custom-rendering)