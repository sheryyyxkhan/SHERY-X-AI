# Installation

Download `SHERY_X_AI-v3.6.1.apk` from the [latest GitHub Release](https://github.com/sheryyyxkhan/SHERY-X-AI/releases/latest). On Android, allow your browser or file manager to install apps from this source when prompted, then open the APK to install it.

## Updating from SHERY X AI v3.6

Version 3.6.1 uses package ID `com.sheryxai.app` and the same signing key as v3.6. Its higher version code lets Android update v3.6 in place, so existing app data should remain with the app. It also fixes the “Releases and community” card tap destination.

The APK is still separate from the original upstream app, which uses a different package ID and signing key. It does not migrate that app's private data.

## Verification

From a computer with `sha256sum`, verify a repository checkout from the `releases` directory:

```sh
cd releases && sha256sum -c SHA256SUMS.txt
```

For a standalone v3.6.1 release download, put the APK and companion `SHA256SUMS-v3.6.1.txt` asset in the same folder, then run:

```sh
sha256sum -c SHA256SUMS-v3.6.1.txt
```
