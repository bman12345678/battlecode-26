# Battlecode 2026 - lollol

Our bots for MIT's Battlecode 2026, Uneasy Alliances. Teams write code to control rats, gather cheese, protect their rat kings, and deal with enemy rats and roaming cats.

We were the top seeded US high school team, "lollol".

## Rundown

- [java/src/goonv23](java/src/goonv23/) - our latest bot.
- [archive/bots](archive/bots/) - all the earlier bots.
- [java](java/) - the main Java project and example bot.
- [crossplay](crossplay/) - the original Java/Python crossplay scaffold.

## Final strategy

Rats spread out to collect cheese and bring it back to kings. Kings share their locations and spawn more rats, while the team expands near cheese mines when it can afford to. Combat uses traps, grabbing and throwing rats, and movement around nearby enemies. There is also logic to avoid cats and create extra kings late in the game.

## Links

- [2026 competition](https://play.battlecode.org/)
- [Game overview](https://battlecode.org/past.html)
- [Game rules (1.2.6)](https://releases.battlecode.org/specs/battlecode26/1.2.6/specs.pdf)
- [Java API (1.2.6)](https://releases.battlecode.org/javadoc/battlecode26/1.2.6/index.html)
