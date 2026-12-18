# Working on WebOS Updater

Read the [implementation plan](README.md) before changing the launcher, installer or update policy.

- Keep product-specific code, branding, credential handling and application data migrations in the consuming repository. Use a generic sample product for isolated tests.
- Preserve offline launch and the last working installation. A download, verification or cleanup failure must leave a complete launchable version whenever one existed.
- Use established update verification libraries. Keep signing keys outside this repository and use disposable lab trust for tests.
- Pair changes to activation or cleanup with interruption, simultaneous launch and in-use version tests. Exercise launcher replacement on Windows and Linux.
- Coordinate metadata changes with [the publisher](https://github.com/CC-David-CC/webos-update-server). Report the exact platform and tests actually run, including any missing native coverage.
