[:arrow_left:](https://github.com/agilesteel/spells/wiki/10-StringOps) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/Configuration)

In the [AnyOpsModule](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FStringOpsModule.scala) spells defines utilities for `Any`:

```scala
scala> class `One + Two`
defined class One$u0020$plus$u0020Two

scala> println(new (`One + Two`).decodedClassName)
some.package.One + Two

scala> println(new (`One + Two`).decodedSimpleClassName)
One + Two
```

[:arrow_left:](https://github.com/agilesteel/spells/wiki/10-StringOps) | [:arrow_right:](https://github.com/agilesteel/spells/wiki/Configuration)