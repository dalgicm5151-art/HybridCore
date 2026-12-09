# Hybrid Server Launcher

HybridCore is a standalone Java launcher for a Minecraft proxy and one or more
backend servers. It manages per-server processes, configuration, compatible
Java runtime fallback, supported software downloads, proxy forwarding setup,
and console health reports.

## Requirements and build

- Java 21 or newer to run/build the launcher
- Maven 3.9 or newer to build

```sh
mvn clean package
```

The runnable launcher is created at `target/server.jar`.

## First run and automatic software setup

Start `java -jar server.jar` once to create `config/hybrid.properties` and the
runtime folders. Choose a software type and Minecraft version for each backend.
When a supported Java server JAR is missing, the launcher attempts to obtain
the software automatically from its integrated upstream API/installer.

```properties
proxy.type=velocity
proxy.minecraft-version=1.21.4
proxy.software-version=latest

lobby.type=paper
lobby.minecraft-version=1.21.4
lobby.software-version=latest

plugin-servers=survival
plugin.survival.type=fabric
plugin.survival.minecraft-version=1.21.4
plugin.survival.software-version=latest
```

Automatic integrations currently cover Paper, Purpur, Fabric, Quilt, Forge,
NeoForge, BungeeCord, SpongeVanilla, Leaves, Leaf, Arclight, Mohist, Pufferfish,
Magma, Canvas, DivineMC, Pumpkin, Limbo, and Velocity/Waterfall proxy downloads. Set
`proxy.minecraft-version` for the proxy download. Forge requires an explicit
installer version (for example `lobby.software-version=47.4.0`). Forge/NeoForge
installers set up their server launch profile and libraries. An optional
`lobby.libs` or `plugin.<name>.libs` ZIP can supply/repair Forge libraries.

Supported server types include Spigot, Folia, Pufferfish, Leaf/Leaves,
Arclight, Mohist, Magma, Sponge, Canvas, DivineMC, Pumpkin, and Limbo; proxy types
include Velocity, BungeeCord, and Waterfall. Integrated types use their
upstream download flow when their software file is missing. Download/API
failures are reported and the launcher does not silently fall back to another
server build.

Pumpkin is downloaded as a native executable: the launcher chooses a release
whose published Minecraft version range includes the configured version,
selects the host OS/architecture asset, and verifies its SHA-256 digest.
Availability depends on Pumpkin's published releases. Backend type values are
open-ended identifiers; use `type=custom` (or another identifier), upload a
Java server JAR under `server-libs/`, and set the matching `*.jar` path to run
other Java server software. To run a compiled native executable (including a
Rust program), set the server's `*.java=rust` and point `*.jar` to the file in
`server-libs/`; the file does not need a `.jar` extension. The launcher runs
that executable directly and does not compile Rust source code. It must be a
Minecraft backend that opens the configured server port.

The launcher does not accept the Minecraft EULA. Review it and set
`eula=true` for each applicable backend before running it. Back up worlds
before switching software or Minecraft versions.

## Health monitoring

Enter this in the launcher console:

```text
/health monitoring
```

The report includes backend software/Minecraft version, process state,
configured maximum heap, RSS memory, CPU, estimated player count, uptime, and
the last known nonzero exit code. See `run/<name>/logs/latest.log` for crash
details. RSS/CPU use Linux `/proc` data and may be unavailable on other
operating systems; player count is inferred from server log lines. The proxy
is shown as a separate process.

## Proxy, mods, and secrets

For supported Velocity + Fabric/Forge/NeoForge combinations, the launcher can
configure forwarding and install the required forwarding mod dependencies.
It generates/synchronizes the Velocity forwarding secret for that feature.
This does not install arbitrary mods/plugins or manage their API tokens and
secrets; install those separately from trusted sources.

Automatic proxy routing covers all configured backends. Forwarding is also
configured for Paper-compatible Magma, Canvas, and DivineMC builds, and
SpongeVanilla uses legacy forwarding. Quilt uses Velocity modern forwarding
only when FabricProxy-Lite publishes a compatible Quilt release for that
Minecraft version; the launcher reports an error instead of starting with
unsupported forwarding.

For Canvas and DivineMC on Minecraft 1.21.x, if the configured backend runtime
is Java 25, the launcher selects a checksum-verified Java 21 runtime to avoid a
reproduced crash in Spark's native async profiler.

Use `proxy.standalonemode=true` to skip the proxy and expose each backend on
its own configured port. Keep backend ports private when using a proxy.
Detailed options, troubleshooting, and commands are documented in
[`KULLANIM_KILAVUZU.txt`](./KULLANIM_KILAVUZU.txt) and
[`USER_GUIDE_EN.txt`](./USER_GUIDE_EN.txt).
