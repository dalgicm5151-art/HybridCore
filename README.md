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
This does not manage plugin/mod API tokens and secrets. The console
`/plugin` and `/mod` commands select compatible sources for each server type;
they do not configure plugin/mod secrets.

```text
/plugin lobby simple voice chat
/mod survival sodium
/plugin proxy luckperms
/plugin pumpkin AppleSkinPumpkin
/plugin limbo ViaLimbo
```

For Modrinth, the launcher uses each target's software type and Minecraft
version to select a compatible loader and verifies the published SHA-512 hash.
Command-installed plugins are placed directly in `run/<target>/plugins/` and
are not re-copied from the manual plugin staging folder on later starts.
Pumpkin plugins come from its [official Marketplace](https://market.pumpkinmc.org/)
as WebAssembly plugins; `/mod` is not supported on Pumpkin. Limbo's official
ViaLimbo and Floodgate-Limbo plugins are downloaded from
[LOOHP Jenkins](https://ci.loohpjames.com/job/ViaLimbo/) build artifacts; its
Modrinth listing is the server distribution, not a plugin. Restart the target
after installation.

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

## Main Proxy integration (optional)

Hybrid Core can optionally run the embedded Main Proxy TCP relay in front of **already-running** Velocity, BungeeCord, or Waterfall listeners. It does not download, install, or start another downstream proxy in this mode. Main Proxy itself is included in the Hybrid Core launcher JAR; no separate Main Proxy JAR is required at runtime.

Enable it in `config/hybrid.properties` and set the real listener addresses of the existing proxy instances:

```properties
main-proxy.enabled=true
main-proxy.bind=0.0.0.0:25565
main-proxy.java=java
main-proxy.proxy-count=3
main-proxy.balancing=least-connections
main-proxy.connect-timeout-ms=1500
main-proxy.health-check-interval-ms=3000
main-proxy.proxy.1.name=Velocity-A
main-proxy.proxy.1.host=127.0.0.1
main-proxy.proxy.1.port=25571
main-proxy.proxy.2.name=BungeeCord-B
main-proxy.proxy.2.host=127.0.0.1
main-proxy.proxy.2.port=25572
main-proxy.proxy.3.name=Waterfall-C
main-proxy.proxy.3.host=127.0.0.1
main-proxy.proxy.3.port=25573
```

The addresses and ports above are examples: replace them with the actual, already-running proxy listeners. Each downstream proxy must listen on a distinct private endpoint; do not reuse the lobby/backend port. Main Proxy listens on `main-proxy.bind`, which should be the public entry point. `proxy.standalonemode=true` cannot be combined with this mode.

Main Proxy is a Layer-4 TCP relay: it does not parse Minecraft packets, create player identities, configure forwarding secrets, or edit the downstream proxy configurations. Configure and test Velocity modern/legacy forwarding or BungeeCord forwarding on each existing proxy and its backends separately. Its `least-connections` policy counts TCP connections relayed through Main Proxy, not the downstream proxy's full player count; health checks only test TCP reachability. This bundled upstream component is an early prototype and has not been load-tested or security-audited, so do not treat it as a production-hardened public edge without your own testing and network restrictions.

## Backups, network monitoring, and Android management

The launcher adds these settings to `config/hybrid.properties`:

```properties
multiple-backup=true
multiple-backup.limit=3
vehicle.recovery=true
mobile-connection.enabled=false
mobile-connection.bind=0.0.0.0
mobile-connection.port=8765
mobile-connection.auto-port=false
mobile-connection.tls=true

github-migration=false
github-migration.servers=
```

Backups are stored in `multiple-backups/spare-1` through the configured limit.
Snapshots are written to a temporary directory and only become eligible after
the complete copy succeeds. A clean server stop sends `save-all flush` and
`stop`; backups are made only after every managed backend confirms the world save
and exits with code 0. If a backend does not emit a recognized save confirmation,
the launcher stops it but skips the automatic backup.
An unclean launcher run can restore the most recent complete snapshot when
`vehicle.recovery=true`. Recovery keeps the prior server directory until the
replacement has been staged successfully. Supported limits are 1, 3, 5, and
10. Use `/backup list` and, after cleanly stopping every backend,
`/backup restore spare-1` to choose a backup manually. Existing live data is preserved
under `multiple-backups/restore-rollback-*`. The network monitor checks the
configured proxy and backend TCP listeners every ten seconds and reports
state/latency changes in the console.

If a failed startup prevents the console from becoming available, run
`java -jar server.jar --list-backups` or
`java -jar server.jar --restore-backup spare-1` while backend ports are stopped.

The HCRP management listener is disabled by default. When enabled it provides
framed, persistent TCP sessions protected by TLS. A random connection password
is generated on first use and shown once; its PBKDF2 verifier is stored with
restricted permissions in `config/mobile-connection.key`. A self-signed TLS
certificate is created in `config/mobile-connection.p12`; verify its SHA-256
fingerprint against the value shown by Hybrid Core, then enter that fingerprint
in the Android app. The fingerprint must be re-pinned when the certificate is
renewed or replaced. Set a custom password securely with
`java -jar server.jar --mobile-key-set` while Hybrid Core is stopped, or rotate it at runtime with
`/mobile key regenerate`; `/mobile disconnect` terminates all current sessions.
Renew the TLS certificate with `java -jar server.jar --mobile-certificate-renew`
while Hybrid Core is stopped, then restart it and update the pinned fingerprint
in each mobile client.
The Android client is in `android-app/` and stores connection details encrypted
with a key held in Android Keystore. Set `mobile-connection.enabled=true` to
start HCRP. Set the bind address and port as needed; `auto-port=true` asks the
operating system for an available port. A listener being bound locally does
not prove that it is reachable from outside the host. Configure the firewall,
NAT, and hosting provider as needed and test from a separate network. Exposing
the management port to the Internet allows authenticated remote server control;
restrict access to trusted networks. The Android client is in `mobile-app/`;
build it with `cd mobile-app && gradle assembleDebug` on a machine with Android
SDK 35 installed. The client stores connection passwords and certificate pins
encrypted with a key held in Android Keystore. While connected, status and log
updates are pushed by the server over the persistent connection; the client reconnects after network
interruptions and can notify about unexpected stops, high RAM use, backup
completion, update availability, and connectivity changes (notification
permission is required).
The app is organized into Overview, Console, Files, Tools, Integrations, and
Plugins tabs. Live status includes player counts inferred from backend log events, per-server RAM/CPU,
and host CPU/RAM/disk charts. The live console shows backend/proxy logs and
sends commands to the selected backend. The root-relative file browser exposes
folders such as `config/`, `run/`, and `server-libs/`; it lists JARs and other
files while opening UTF-8 text configuration files for editing and device
import/export. File edits are limited to 128 KiB; paths cannot escape the
launcher root or follow symbolic links, binary files cannot be edited, and
deletion requires confirmation and only applies to regular files.

The mobile AI assistant supports Google Gemini and OpenAI. Only the administrator
can configure the shared provider and API key; the key is AES-GCM encrypted on
the HybridCore host with owner-only file permissions and is never sent back to
the app. Delegated users need the `ai.use` permission. The user chooses whether
AI may inspect server status/recent logs and whether it may propose control
actions. Prompts are sent only after per-request disclosure/confirmation;
proposed Minecraft commands and start/stop/restart actions require an additional
explicit approval before being sent over HCRP.

The Integrations tab also manages user access. The main HCRP connection is the
administrator; it can issue per-user `.hcc` access files with selected
permissions for server/console control, file access, backups, updates, GitHub,
plugins, and integrations. Files use AES-256-GCM and a passphrase chosen by the
administrator, which must be shared separately. The server stores only password
verifiers and permission metadata, atomically claims each file's ID on first
authentication, and binds it to that device for later reconnects. Reusing the
file on another device is rejected; permission changes and revocation are
enforced by HCRP and disconnect active sessions. Delegated profiles do not show
the host/port, connection password, TLS fingerprint, or administrator controls.

The Plugins tab searches Modrinth for plugins, mods, modpacks, and shaderpacks.
Plugins and mods use the target's software and version checks plus SHA-512
verification. Modpacks add required server mods and server overrides without
overwriting existing files; client-only pack files are not installed. Shaderpack
ZIPs are downloaded from the Modrinth CDN, SHA-512 verified, and exported using
Android's document picker to a Minecraft client folder (never to the game server).
HCRP stays in a foreground service while connected so backgrounding or
dismissing the app task does not intentionally close the session; Android
force-stop and system restrictions can still stop foreground services.

### HCRP wire protocol

Each message is a four-byte unsigned big-endian byte length followed by a
UTF-8 JSON envelope: `{"type":"...","id":"...","payload":{...}}`. The length
includes the JSON bytes only and is limited to 1 MiB. TLS 1.2 or newer is
required; Android validates the self-signed certificate by its configured
SHA-256 pin. After TLS setup, the server sends `AUTH` with a random challenge,
salt, and PBKDF2 iteration count. The client answers with `AUTH` containing
the username and HMAC-SHA256 of the challenge using its PBKDF2-derived key;
the password itself is never sent. Delegated users also provide their one-use
ticket and device ID. The server binds a ticket to its first device after
successful authentication and checks the user's stored permissions for every
operation. Successful authentication returns `AUTH_SUCCESS`; otherwise the
server returns `AUTH_FAILED`.

Authenticated request types are `HEARTBEAT`, `PROFILE`, `STATUS`, `CONSOLE`, `COMMAND`,
`START`, `STOP`, `RESTART`, `BACKUP_LIST`, `BACKUP_CREATE`, `BACKUP_RESTORE`,
`UPDATE_CHECK`, `UPDATE_APPLY`, `MIGRATION_EXPORT`, `FILE_LIST`, `FILE_READ`,
`FILE_WRITE`, `FILE_DELETE`, `ACCESS_CREATE`, `ACCESS_LIST`, `ACCESS_UPDATE`,
`ACCESS_REVOKE`, `AI_CONFIG_STATUS`, `AI_CONFIG_SET`, `AI_CHAT`,
`MODRINTH_SEARCH`, `MODRINTH_INSTALL`, and `DISCONNECT`.
Responses use `RESULT`, `ERROR`, or the corresponding `HEARTBEAT` response.
`STATUS` and changed `CONSOLE` data are also pushed asynchronously. A command
is limited to 4096 UTF-8 bytes. The listener accepts at most eight authenticated
sessions and two per source IP.

Run the Linux HCRP protocol smoke tests after building with:

```sh
mkdir -p target/hcrp-test-classes
javac --release 21 -cp target/classes -d target/hcrp-test-classes tests/HCRPIntegrationSmokeTest.java
java -cp target/classes:target/hcrp-test-classes dev.hybridserver.HCRPIntegrationSmokeTest
```

These tests exercise TLS pinning, authentication and rotation, multi-client
limits, fragmented frames, live updates, file operations and path/symlink
rejection, management-message dispatch, and occupied-port errors. Windows
hosting, public firewall/NAT reachability, and Android device behavior require
separate platform/device testing.

## Software updates

The launcher supports explicit update checks and installs for these backend
types: Paper, Purpur, Folia, Pufferfish, Leaf/Leaves, Spigot, Arclight, Mohist,
Magma, Sponge, Canvas, DivineMC, Fabric, and Limbo.

```text
/update check lobby
/update apply lobby
```

An update check downloads a candidate into a temporary directory and compares
its SHA-512 with the installed artifact. Applying an update requires all
backends to be cleanly stopped and `multiple-backup=true`; the launcher makes a
data backup, preserves the old software artifact, and starts the new build.
If startup fails, it restores the previous artifact and attempts to restart
the old build. The configured Minecraft version is not changed. Proxy,
Forge/NeoForge, Quilt, native, and custom software update checks are not
implemented; these are rejected rather than silently changed.

## GitHub server migration

GitHub migration is opt-in. The destination repository must be private, and a
token with repository contents read/write access must be provided in the
`HYBRID_GITHUB_TOKEN` environment variable (never in the properties file).
Automatic import is configured per backend:

```properties
github-migration=true
github-migration.servers=survival
github-migration.survival.repo=owner/private-repo
github-migration.survival.branch=main
```

At startup, a listed server is imported from
`hybrid-servers/<server-name>/` only if its local server directory does not
already exist. Imports are staged and refuse to overwrite existing files.
For export, cleanly stop the target and use `/migration export survival`; each
server is written below its own repository folder. Common credential/key/token
files and logs are excluded from exports. Individual files at or above 100 MiB
and transfers above 1 GiB are rejected; Git LFS pointer content is not fetched
by this integration. The API and Android app also expose backup listing,
creation/restoration, latest logs, supported update actions, and stopped-server
export. Import remains a startup/configuration operation.
