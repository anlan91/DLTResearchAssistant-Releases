# DLTResearchAssistant V15 — Public Releases

This repository contains **Android release artifacts only**. The application source repository remains private.

## Publishing a release

1. Create a GitHub Release in this repository. Use a tag such as `v2.2.1`.
2. Upload exactly one installable APK asset, for example `DLTResearchAssistant-v2.2.1.apk`.
3. Put the exact metadata lines below in the release description (do not put them in a code block):

```text
versionCode=17
versionName=2.2.1
```

4. Publish the release as a normal, non-draft, non-prerelease release.
5. Confirm the uploaded APK appears in the release assets and GitHub exposes its SHA-256 asset digest (`sha256:<64 hex characters>`) through the Releases API.

## Important compatibility and security rules

- Never upload source code, signing keystores, passwords, tokens, or private keys here.
- Every update APK must use application ID `com.example.dltassistant`.
- Every update must be signed with the **same signing certificate** as the already-installed app. A different certificate cannot update the installed app.
- `versionCode` must be greater than the previously published version. The APK's internal versionCode and versionName must exactly match the release description.
- Do not publish unsigned APKs. The Android app verifies the GitHub asset SHA-256 digest and APK package/version metadata before offering installation.
- Keep the release asset filename ending in `.apk`.

The app checks the latest published release at:

`https://api.github.com/repos/anlan91/DLTResearchAssistant-Releases/releases/latest`
