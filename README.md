# Babric Example Mod

An example mod for Minecraft Beta 1.7.3 using Babric, with MCP mappings and a testing setup.

This isn't maintained, use https://github.com/calmilamsy/stationapi-example-mod instead.

## Requirements

- JDK 21 or newer to run Gradle.
- Java 17 to run the game. Gradle downloads it if it isn't installed.

The built mod targets Java 8.

## Setup

For IDE setup, see the [fabric wiki page](https://fabricmc.net/wiki/tutorial:setup) for your IDE.

| Command | What it does |
|---------|--------------|
| `./gradlew build` | Builds the mod into `build/libs/` and runs the tests |
| `./gradlew runClient` | Starts the game with the mod |
| `./gradlew genSources` | Decompiles Minecraft so you can read it with mapped names |

## Mappings

This template uses [babric MCP mappings](https://github.com/ChadGamer82342/babric-MCP-Mappings) (`b1.7.3-v2.0`, pulled from JitPack) instead of Barn. Class, method and field names follow MCP, so code written against Barn names needs renaming.

- The mappings are used with a client-only Minecraft jar (`clientOnlyMinecraftJar()` in `build.gradle`), so develop and test against the client.
- `yarn_mappings` in `gradle.properties` is no longer used. To change mappings, edit the `mappings` line in `build.gradle`.

## Testing

The testing platform is [JUnit 6](https://junit.org/), with [PIT](https://pitest.org/) for mutation testing. No tests are included yet.

Put tests in `src/test/java/` and run them with:

```sh
./gradlew test
```

Tests are compiled for Java 17, while the mod itself stays on Java 8.

`./gradlew pitest` checks how well your tests catch changes to the code. It fails with "No mutations found" until you add a `pitest` block to `build.gradle` that points `targetClasses` at your package. PIT also needs `junit5PluginVersion` set there to run JUnit tests.

## Compiler warnings

The mod compiles with `-Werror`, so a warning in `src/main` fails the build.

## License

This template is available under the CC0 license. Feel free to learn from it and incorporate it in your own projects.
