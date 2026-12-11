# Attribute Compat Fix (Forge 1.20.1)

Fixes `IllegalArgumentException: Can't find attribute scgextra:general_damage_mult`
(Call to Arms -> FrostFields damages an entity that SCG Extra never gave the attribute to)
and the whole class of "Can't find attribute X" crashes.

## Build
Requires JDK 17 and an internet connection (Gradle downloads Forge).
Easiest: download the Forge 1.20.1-47.4.0 MDK from files.minecraftforge.net, copy its
`gradlew`, `gradlew.bat` and `gradle/` folder into this directory (or run `gradle wrapper`), then:

    ./gradlew build

The jar is in `build/libs/attrcompat-1.0.0.jar`. Put it in `mods/` (client and server).

## Config  (config/attrcompat-common.toml)
- registration.namespaces / registration.attributes : attributes added to every living entity type
- fallback.mode : OFF | MODDED (default) | ALL
- fallback.excluded, fallback.logFallbacks
