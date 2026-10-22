Sometimes you'll be able to specify a string of glyphs that can modify the dice pool under specific circumstances. Below you'll find all the possible glyphs and the change they cause when building a dice pool. The position of a glyph in the string doesn't determine the order in which the different types of modifications are applied; the order is determined by the steps described on the _Genesys Core Rulebook p19-23_. The same glyph can be repeated multiple times, each time causing the change to be applied once more. The whole string must be made of valid glyphs; see [Invalid strings](#invalid-strings) for what happens otherwise.

|                 Glyph                  |    Type    | Dice Pool Change                                   |
|:--------------------------------------:|:----------:| -------------------------------------------------- |
|                 **P**                  |    Die     | Adds a "Proficiency" die                           |
|                 **A**                  |    Die     | Adds an "Ability" die                              |
|                 **B**                  |    Die     | Adds a "Boost" die                                 |
|                 **C**                  |    Die     | Adds a "Challenge" die                             |
|                 **D**                  |    Die     | Adds a "Difficulty" die                            |
|                 **S**                  |    Die     | Adds a "Setback" die                               |
|                 **t**                  |   Symbol   | Adds a "Triumph" symbol                            |
|                 **s**                  |   Symbol   | Adds a "Success" symbol                            |
|                 **a**                  |   Symbol   | Adds an "Advantage" symbol                         |
|                 **d**                  |   Symbol   | Adds a "Despair" symbol                            |
|                 **f**                  |   Symbol   | Adds a "Failure" symbol                            |
|                 **h**                  |   Symbol   | Adds a "Threat" symbol                             |
|                 **^**                  |   Grade    | Upgrades an "Ability" die to a "Proficiency" die   |
|                 __*__                  |   Grade    | Upgrades a "Difficulty" die to a "Challenge" die   |
|                 **_**                  |   Grade    | Downgrades a "Proficiency" die to an "Ability" die |
|                 **~**                  |   Grade    | Downgrades a "Challenge" die to a "Difficulty" die |
| **-**_≪Replace-with-Die/Symbol-Glyph≫_ | Die/Symbol | Removes a die or symbol                            |

## Edge cases

- **Nothing to upgrade:** when the pool has no "Ability" die, **^** adds an "Ability" die instead. Likewise, **\*** adds a "Difficulty" die when the pool has no "Difficulty" die.
- **Nothing to downgrade or remove:** **_**, **~** and the **-** prefix do nothing when the pool has no die or symbol of that kind. A count never goes below zero.

### Invalid strings

What happens to a string holding an invalid glyph depends on where it is entered:

- **Pool modification effect:** the value is cleared when the effect is saved, so the effect adds nothing to the pool.
- **Default Difficulty setting:** the default difficulty, `DD`, is used instead.
- **`@pool[…]` enricher:** the text is left as it is, without dice icons.
