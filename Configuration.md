Spells uses [typesafe's config library](https://github.com/typesafehub/config). It looks for the default configuration files like `reference.conf` or `application.conf` etc. However, these only allow a _"per application"_ level of configuration. Spells goes a step further and allows a _"per user"_ configuration. Simply copy the [reference.conf](https://github.com/agilesteel/spells/blob/master/src/main/resources/reference.conf) file into your home folder and rename it to `.spells.conf`.

The fallback chain is thus as follows: `.spells.conf` :arrow_right: `application.conf` :arrow_right: `reference.conf`.

It is possible to access the configuration values programmatically, by replacing `spells` with `SpellsConfig` and calling `def value`:

```
spells {
  terminal {
    WidthInCharacters = 160
  }
}
```

```scala
val width: Int = SpellsConfig.terminal.WidthInCharacters.value
```

Note: the type can be inferred, but is left for demonstration purposes.