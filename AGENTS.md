# BanManager WebEnhancer — Agent Notes

Minecraft plugin required by BanManager-WebUI (feeds it player/punishment
data). Same architecture as the BanManager plugin: Gradle (Kotlin DSL),
Stonecutter multi-version Fabric, platform modules for Bukkit, Bungee, Sponge
and Velocity.

## Gradle project names ≠ directory names

| Project | Directory |
|---|---|
| `:BanManagerWebEnhancerCommon` | `common/` |
| `:BanManagerWebEnhancerBukkit` | `bukkit/` |
| `:BanManagerWebEnhancerBungee` | `bungee/` |
| `:BanManagerWebEnhancerSponge` | `sponge/` |
| `:BanManagerWebEnhancerVelocity` | `velocity/` |
| `:BanManagerWebEnhancerLibs` | `libs/` |
| `:BanManagerWebEnhancerE2E` | `e2e/` |
| `:fabric` | `fabric/` (versions 1.20.1, 1.21.1, 1.21.4, 1.21.11) |

## Prerequisite: publish BanManager to Maven Local first

Every module compiles against unpublished `me.confuser.banmanager:*:8.0.0-SNAPSHOT`
artifacts (e.g. `BanManagerFabric-mc1.20.1`, `BanManagerCommon`), resolved from
`mavenLocal()`. Build failures of the shape "could not resolve
me.confuser.banmanager:…" mean no local copy exists. Check out a sibling
BanManager clone and run `./gradlew publishToMavenLocal` there before building
this repo — CI does exactly that (`.github/workflows/build.yml`), and also
clears stale loom-cache copies afterwards:

```bash
find .gradle/loom-cache -path "*BanManager*" -exec rm -rf {} +
```

## Commands

```bash
./gradlew assemble
./gradlew :BanManagerWebEnhancerCommon:test
./gradlew test -x :BanManagerWebEnhancerE2E:test
./gradlew clean assemble -x :BanManagerWebEnhancerE2E:clean
```

- `:BanManagerWebEnhancerE2E:*` tasks require Docker — exclude them locally
  when it isn't available; E2E runs in GitHub Actions.
- The common test suite forks a JVM per test class (`forkEvery = 1`) and uses
  mariaDB4j (embedded MariaDB) for storage tests, so expect it to take a while
  and to unpack native DB binaries.
- `:fabric:<mc>:remapJar` is the memory-hungry task; with parallel execution
  enabled in the root `gradle.properties`, low-RAM machines can OOM — adjust
  the environment before suspecting a code failure.
- JDK: CI builds on 17 and 21. The pinned Mockito 5.14.2 / JaCoCo 0.8.12
  cannot handle Java 25 classes (mock instrumentation fails, coverage agent
  throws) — run tests on Java 21 or lower, or bump those pins for JDK 25.

## Commits and PR titles

Conventional-commit style, lowercase after the colon — e.g. `chore:
modernise build and tests for Java 17 baseline`. PR titles use the same
style (not sentence case); a single-commit PR keeps its commit's title.
Commit messages reference the PR or issue number in parentheses when one
exists (`(#42)`).
