# Squishies changelog

## 61.2.0 — build 61200 (experimental, 2026-12-25)

- Adds the Tank Forge-style in-app updater: one silent check on launch and a manual **Settings → App updates → Check for updates** action, with a Stable/Experimental channel picker.
- Verifies every update before installing: exact size, SHA-256 digest from the GitHub release asset metadata, package name, versionCode, minimum SDK and the pinned release certificate; only then is the APK handed to Android's PackageInstaller.
- Release system: source-only git repository; the signed APK is attached to this public feed release and archive only. No build artifacts are committed.
- First build signed with the Squishies system release key.
