# Releases and the incoming folder

APK Namer releases are built by the **Release** workflow ([`release.yml`](../.github/workflows/release.yml)). Every release has
one asset named with the version, `ApkNamer-vX.Y.apk`, and notes taken from [`CHANGELOG.md`](../CHANGELOG.md) followed by the APK's
SHA-256. The published APK is always the minified release build (R8 and resource shrinking).

Download links:
- latest release page: `https://github.com/zigh2/ApkNamer/releases/latest`
- one version: `https://github.com/zigh2/ApkNamer/releases/download/vX.Y/ApkNamer-vX.Y.apk`

## The version

The version lives in one place, the [`VERSION`](../VERSION) file (for example `1.12`). `app/build.gradle.kts` reads it, and
`versionCode` is `major*10000 + minor*100 + patch` (`1.12` gives `11200`), so minor and patch numbers must be 99 or less.
For every new version:
1. change `VERSION`;
2. add a section `## [X.Y]` below `## [Unreleased]` in `CHANGELOG.md`. It becomes the release notes, and CI fails if it is missing.

## Three ways to publish

1. **Sync (normal way).** New project files reach `main` with a version that has no release yet, for example synced by
   GitHub Zip Sync. The workflow starts by itself, runs the unit tests, builds the APK and publishes the release.
   Nothing else to do. If the version already has a release, the run does nothing.
2. **By hand.** Open the *Actions* tab, choose **Release**, press *Run workflow* and leave *zip* empty: the project as it is on
   `main` is built and released. Tick *force* to rebuild and re-upload the APK of a version that is already released.
3. **Zip drop.** Upload `ApkNamer-vX.Y.zip` into this folder on `main`. The workflow replaces the project with the zip
   contents (keeping `.git`, this folder and `.github/workflows/`), builds, commits the new state, deletes the zip and
   publishes. The version is read from the `VERSION` file inside the zip, otherwise from the zip name (`v1.12` or `v1_12`).

If the tests or the build fail, **nothing is published**. In the sync case the repository keeps the new files; fix the problem
and sync again with a higher version. In the zip case nothing is committed and the zip stays here.

This folder is kept in the repository so the links to this page work. When the project is synced as a whole zip, this file
must be inside that zip, because a sync makes the repository identical to the zip.

Workflow files change only with a sync or a normal commit: a workflow run cannot change them. GitHub Zip Sync updates them if
its token has the *Workflows* permission.

## Release signing (one-time setup)

Without the secrets below the APK is **debug-signed**: every build gets a different key, so it cannot be installed over a
previous version and the old one has to be uninstalled first. With them, every release is signed with the same key and
updates install normally.

1. Create a keystore on your computer (keep it **out of the repository**; `.gitignore` already excludes `*.jks` and `*.keystore`):

   ```bash
   keytool -genkeypair -v -keystore release.jks -alias apknamer \
     -keyalg RSA -keysize 4096 -validity 10000
   ```

2. Encode it as one line of text:

   ```bash
   base64 -w0 release.jks
   ```

3. In the repository open *Settings → Secrets and variables → Actions* and add four repository secrets:

   | Secret | Value |
   |---|---|
   | `KEYSTORE_BASE64` | the output of the `base64` command |
   | `KEYSTORE_PASSWORD` | the keystore password |
   | `KEY_ALIAS` | `apknamer` (the alias used above) |
   | `KEY_PASSWORD` | the key password |

4. Back up `release.jks` and its passwords somewhere safe. If they are lost, users must uninstall the app once to install a
   build signed with a new key.
