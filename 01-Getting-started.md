## Dependency Injection (DI)

1. Seamless (100% trust)

    ```scala
    package com

    import spells._

    package object company extends Spells
    ```
2. Transparent (0% trust)

    ```scala
    private object Spells extends spells.Spells
    ```

## Usage

1. Seamless implicit usage (requires seamless DI and a company level style guide for imports)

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
    import Spells._ // note, that your object is imported, spells, the library only provides Spells as a trait
    ```
