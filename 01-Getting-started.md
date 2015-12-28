[:arrow_right:](https://github.com/agilesteel/spells/wiki/02-ANSI-escape-codes)

Spells itself does not provide an "all you can eat" `object`, it provides a `trait` instead! Therefore, there are several ways to use spells in your project. They all depend on how much you trust spells.

## Dependency Injection (DI)

1. Seamless (100% trust)(recommended)

    ```scala
    package com

    import spells._

    package object company extends Spells
    ```

2. Transparent (50% trust)

    ```scala
    private object Spells extends spells.Spells
    ```

3. Partial (0% trust) ([read more](https://github.com/agilesteel/spells/blob/master/src%2Fmain%2Fscala%2Fspells%2FSpells.scala))

    ```scala
    private object PartialSpells extends spells.A with spells.B with spells.C
    ```

## Usage

1. Seamless implicit usage (requires seamless DI and a company wide style guide related to packages and imports)(recommended)

    ```scala
    package com.company
    package core
    package controller

    // spells is already injected, because of the way the `package` keyword is used
    ```

2. Seamless explicit usage (requires seamless DI)

    ```scala
    package com.company
    package core
    package controller

    import com.company._ // spells requires explicit injection
    ```

3. Transparent usage (requires transparent DI)

    ```scala
    import Spells._
    ```

4. Partial usage (requires partial DI)

    ```scala
    import PartialSpells._
    ```

Note: all examples in the wiki assume seamless DI with implicit usage, unless explicitly stated otherwise.

[:arrow_right:](https://github.com/agilesteel/spells/wiki/02-ANSI-escape-codes)