# Installation

1. Download `SHERY_X_AI-v3.6.apk` from the [latest GitHub Release](https://github.com/sheryyyxkhan/SHERY-X-AI/releases/latest).
2. On Android, allow your browser or file manager to install apps from this source when prompted.
3. Open the downloaded APK and confirm installation.

## Package and app data

This APK uses the package ID `com.sheryxai.app`. It installs separately from the original app and does not migrate the original app's private data.

The APK is signed with a rebrand-specific key. Android will not treat it as an update signed by the original developer. Keep the original app installed if you still need its data.

## Verification

From a computer with `sha256sum`, verify a repository checkout from its `releases` directory:

```sh
cd releases && sha256sum -c SHA256SUMS.txt
```

If you downloaded the APK and `SHA256SUMS.txt` release asset into the same folder, run `sha256sum -c SHA256SUMS.txt` from that folder.
