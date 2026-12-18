# WebOS Updater

**Status — design plan.** The first target is a per-user Rust launcher and installer for Windows 11 x86_64 and Ubuntu Linux x86_64. QCodex will be the first consumer. This repository contains no executable or installer yet.

An application should be able to pin the updater, ship one native installer and receive verified releases later. The launcher should start a working local copy immediately, including during a slow download or a network outage.

## What belongs here

| Planned area | Responsibility |
| --- | --- |
| `crates/updater-core/` | Verify metadata and downloads, select eligible releases, coordinate writers and recover interrupted transactions. |
| `crates/launcher/` | Resolve the active version, forward arguments, start the application, run background checks and manage launcher updates. |
| `crates/installer/` | Install the initial verified payload per user, repair incomplete installs and remove managed files safely. |
| `platform/windows/`, `platform/linux/` | Implement native process handling, file locking, durable activation and command registration. |
| `fixtures/`, `tests/`, `examples/` | Exercise a small sample product, verified test repositories and interrupted operations on both platforms. |

The product supplies its identity, command name, packaging, repository URL, channel policy, compatibility rules and local readiness signal. Its build embeds the initial trusted public root independently of downloaded metadata. The updater has no dependency on model providers, application credentials, accounting or compute services.

## Command contract

The installed command name comes from the product. These are the required behaviors for the first consumer.

| Invocation | Expected result |
| --- | --- |
| `qcodex` | Start the selected local runtime. Schedule a check when due without blocking startup. |
| `qcodex version` | Show local runtime and launcher versions and the selected channel, even offline. |
| `qcodex update` | Check now, verify and prepare an eligible release for subsequent launches. Report the outcome. |
| `qcodex update --check` | Report eligibility without downloading a runtime or changing the active version or channel. |
| `qcodex update --channel beta` | Persist the beta preference and check the authorized beta track. |
| `qcodex update --channel stable` | Return to stable. Keep the working runtime if no compatible stable release is available. |

Forward other arguments, working directory, terminal streams, cancellation and exit status to the product. Preserve existing product-specific options and subcommands. A failed update must leave the application usable.

## Implementation order

1. **Install and run offline.** Separate versioned runtimes, launcher versions, updater state and staging space from application data. Install without elevation, WSL or separately installed Python, Node.js, Rust or build tools. Make interrupted first installs safely repeatable. Register only the product command.
2. **Verify before installing.** Select a maintained Rust implementation of [The Update Framework (TUF)](https://theupdateframework.github.io/specification/latest/). Test against the publisher with a disposable trust root. Persist trusted metadata versions. Reject stale, expired or incorrectly signed metadata and verify target identity, platform, channel, compatibility, length and digest before use.
3. **Coordinate background work.** Check on a product-defined schedule with bounded retries. Let one updater per user and product stage a release while other launches use the active version. Recheck the selected channel and installed generation before committing. An older worker must never overwrite a newer decision.
4. **Activate and recover.** Stage on the installation volume, check space, validate extracted paths and persist a complete candidate before atomically changing the active reference. Record enough transaction state to recover after a crash or reboot. Keep the previous approved version until the candidate signals local readiness.
5. **Protect live sessions.** Bind each process and its helpers to one runtime for their lifetime. Track in-use versions across processes, including long-lived app servers. Reclaim only unused versions outside the active and recovery set. An old session can outlive several upgrades.
6. **Update the launcher.** Verify the launcher as a separate target. Use a stable entry point and versioned launcher binaries so Windows never needs an in-use executable overwritten. Confirm a new launcher can start the runtime before retiring its fallback. Test an update that requires a newer launcher first.

### Recovery rules

| Condition | Required behavior |
| --- | --- |
| Network loss, low disk space or interrupted staging | Launch the approved version. Discard or revalidate partial work before retrying. |
| Reboot during activation | Resolve to a complete old or new installation. Never run a partial tree. |
| Candidate repeatedly fails before readiness | Restore the last known good version and quarantine the failing release identity. Avoid retry loops. |
| User cancels, inference is offline or a normal command fails | Do not treat these as evidence of a defective runtime. |
| Channel switch or local fallback | Keep trusted metadata history intact. Only select targets allowed by the current policy. |

## How to verify the first release

Use [webos-update-server](https://github.com/CC-David-CC/webos-update-server) for publication fixtures and [webos-test-lab](https://github.com/CC-David-CC/webos-test-lab) for clean-machine tests. Record startup latency, download size, peak staging space, retained disk use and recovery time.

On **each OS**, demonstrate a real installation followed by three consecutive automatic upgrades, a skipped release, both channel transitions and launcher replacement. Keep two old processes alive during activation. Verify correct behavior under concurrent updates, rejected artifacts, failed startup, interruption and reboot. Compare product data before and after recovery. Unit tests alone cannot establish native installer success.
