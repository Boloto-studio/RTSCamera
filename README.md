# RTS Camera

Client-side Forge mod for Minecraft 1.20.1 that adds a top-down, RTS-style camera for placing MineColonies buildings.
Other mods can use its small API, described in [API.md](API.md).

## Build
Run `./gradlew build` with Java 17. The mod ends up in `build/libs/`.

## Releasing
GitHub Actions builds every push; the jar is attached to the run as `mod-jar`. To release a version:

1. Set `mod_version` in `gradle.properties` and push it to `main`.
2. Tag that commit with the same version and push the tag: `git tag vX.Y.Z && git push origin vX.Y.Z`.

The build then creates a GitHub release with the jar attached. It fails if the tag and `mod_version` differ.
