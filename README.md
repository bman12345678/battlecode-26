# Battlecode 2026

Our bots for MIT's Battlecode 2026, Uneasy Alliances. Teams write code to control rats, gather cheese, protect their rat kings, and deal with enemy rats and roaming cats.

We were the top seeded US high school team.

## What's here

- [java/src/goonv23](java/src/goonv23/) - our latest bot in this repo.
- [archive/bots](archive/bots/) - all the earlier bots, including `winningbot`.
- [java](java/) - the main Java project and example bot.
- [crossplay](crossplay/) - the original Java/Python crossplay scaffold, kept together with its docs and tests.

Both branch histories are merged here. All existing code is preserved; the folders have just moved. The crossplay scaffold uses older APIs and isn't a ready-to-run 2026 setup.

## Last strategy

From the `goonv23` code: rats spread out to collect cheese and bring it back to kings. Kings share their locations and spawn more rats, while the team expands near cheese mines when it can afford to. Combat uses traps, grabbing and throwing rats, and movement around nearby enemies. There is also logic to avoid cats and create extra kings late in the game.

## Running

Use JDK 21. From `java/`, run:

```powershell
.\gradlew.bat build
.\gradlew.bat run -PteamA=goonv23 -PteamB=examplefuncsplayer
```

On macOS/Linux, use `./gradlew` instead. See [the Java scaffold notes](java/README.md) for more commands and [the folder guide](docs/layout.md) for older versions.

## Links

- [2026 competition](https://play.battlecode.org/)
- [Game overview](https://battlecode.org/past.html)
- [Game rules (1.2.6)](https://releases.battlecode.org/specs/battlecode26/1.2.6/specs.pdf)
- [Java API (1.2.6)](https://releases.battlecode.org/javadoc/battlecode26/1.2.6/index.html)

The main scaffold still pins engine version 1.0.5; the links above are for 1.2.6.
