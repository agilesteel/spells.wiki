Spells provides an implicit conversion from `Any` to `AnsiString`,
which in turn provides a method called `in`, which expects an instance of `AnsiModule#AnsiStyle` as its argument
and returns a `String` produced by the `toString` method called on `Any` wrapped in the given style. This means that `in` can be called on any type:

```scala
scala> 1337 in Cyan
res0: String = 1337
```

Spells provides convenience methods out of the box, which call `in` behind the scenes. Here is the same example rewritten using one of the convenience methods:

```scala
scala> 1337.cyan
res0: String = 1337
```