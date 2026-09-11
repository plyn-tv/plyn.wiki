# PlxNative

PlxNative is an unofficial native Plex client for LG webOS televisions. It browses movies and TV shows from your own and shared Plex Media Servers and uses the television's hardware video decoder.

## Install

1. Check [Compatibility](Compatibility).
2. Download `com.beb.plxnative_X.Y.Z_arm.ipk` from the [latest release](https://github.com/GLinnik21/plx-native/releases/latest).
3. Install it with the [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel) or [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop).
4. Open PlxNative and use the QR code to sign in to Plex.

Normal installation does not require root, and most televisions need no root action for playback. LG Developer Mode expires and removes applications installed through it unless the session is renewed. A Homebrew Channel installation does not have that expiry.

If you downloaded the IPK yourself, compare it with the `ipk.sha256` file attached to the same release:

```sh
shasum -a 256 com.beb.plxnative_X.Y.Z_arm.ipk              # macOS
sha256sum -c ipk.sha256                                    # Linux
certutil -hashfile com.beb.plxnative_X.Y.Z_arm.ipk SHA256  # Windows
```

If video fails, start with [Troubleshooting](Troubleshooting). Use a sandbox repair only when PlxNative specifically reports `jail_missing_rtkmem`.

- [Rooted sandbox repair](Sandbox-repair-rooted)
- [Experimental Developer Mode repair without root](Sandbox-repair-Developer-Mode)

Current release: [v0.6.5](https://github.com/GLinnik21/plx-native/releases/tag/v0.6.5). Full release notes, checksums, package contents, test evidence and known issues remain with each GitHub release.
