# Experimental non-root sandbox repair

> **Experimental:** this procedure has not been completed on an affected non-rooted television. Stop if webOS Dev Manager reports `permission denied`. Do not work around it with `chmod`, `chown` or a root command.

Use this only when PlxNative reports `jail_missing_rtkmem` and the app was installed through LG Developer Mode. It places LG's signed, version-matched jail configuration in PlxNative's own application directory.

## Get the matching LG files

1. In webOS Dev Manager, open **Info** and copy **webOS version**. This is the platform release, not the firmware number shown in TV Settings. For the issue #74 set these were `4.10.0` and `05.40.20` respectively.
2. Download both files directly from LG, replacing `WEBOS_VERSION` with that exact Dev Manager value:

   ```text
   https://developer.lge.com/common/file/DownloadFile.dev?sdkVersion=WEBOS_VERSION&fileType=conf
   https://developer.lge.com/common/file/DownloadFile.dev?sdkVersion=WEBOS_VERSION&fileType=sig
   ```

3. Keep the filenames `jail_app.conf` and `jail_app.conf.sig`. Do not edit the files or change line endings; the signature covers the exact bytes.

## Back up and install

1. Fully close PlxNative.
2. In Dev Manager **Files**, open:

   ```text
   /media/developer/apps/usr/palm/applications/com.beb.plxnative
   ```

3. If either file already exists, download each original into a separate backup folder. Do not delete a file unless its backup completed.
4. Delete the old `jail_app.conf`, then the old `jail_app.conf.sig`. Delete only those exact files.
5. Upload the new `jail_app.conf.sig` first, then upload `jail_app.conf` last. Keep PlxNative closed until both transfers finish.

If any delete or upload fails, stop. Remove a partially installed new pair and restore the originals, signature first and configuration last. If both files were originally absent, leave both absent.

## Restart and test

1. Keep Developer Mode enabled.
2. Turn the TV fully off, unplug it for about 10 seconds, reconnect it and reopen PlxNative.
3. Retry the same video.

If PlxNative no longer launches, delete only the two new files in Dev Manager, restore any originals in the same signature-first order, power-cycle and reopen the app. Reinstalling the app or deleting its data is not required for this rollback.

The inspected webOS 4.10.2 jailer verifies an app-local pair against LG's signing certificate bundle, and LG's 4.10.0 configuration contains the `/dev/rtkmem` rule. Application-directory write permission, trust acceptance, playback and persistence remain untested on the affected non-root TV. Check the pair again after an app reinstall, firmware update or Developer Mode expiry.

Read the [full versioned guide and evidence](https://github.com/GLinnik21/plx-native/blob/v0.6.5/docs/non-root-video-sandbox.md) before trying the procedure.
