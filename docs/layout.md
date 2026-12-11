# Folder guide

The merge keeps both histories and all original files. Java class names and package names are unchanged.

| Before | Now |
| --- | --- |
| `main`: Gradle files, version files, and `src/` | `java/` |
| `main`: `goonv23/` | `java/src/goonv23/` |
| `main`: other `goon*` folders and `winningbot/` | `archive/bots/` |
| `main`: `README.md` | `java/README.md` (original scaffold notes) |
| `crossplay`: all files | `crossplay/` |

`java/src/` contains the latest bot and the main example. Older versions stay outside the default build so experiments don't interfere with it. To try an older bot, copy its whole folder from `archive/bots/` into `java/src/`, then pass its package name with `-PteamA=...` or `-PteamB=...`. Some versions may need a different engine release.

The saved versions are `goon`, `goonv2`, `goonv3`, `goonv4`, `goonv5`, `goonv6`, `goonv8`, `goonv10`, `goonv21`, and `winningbot`. `goonv23` is the latest version added in the original main branch history.

The crossplay branch is an early scaffold. Its Java example still uses soldier/mopper/tower APIs, and its Python launch task refers to an engine project that isn't included. It is preserved as-is, including its original README files; those instructions may require additional setup or updates.

Build outputs, downloaded clients, and match replays stay in their respective project folders and are ignored by Git.
