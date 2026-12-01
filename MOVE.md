# Moving to the new Pixel Disc

![Back up, check the file, switch, restore](screenshots/move.png)

Because of a technical problem with the app's signing key, **version 1.1.1 and older can't update to this version by themselves**. Please don't press "Update now": it won't work. Your current app keeps working and your music files are safe, so **there's no rush**.

**Uninstalling without a backup deletes your playlists, favorites, play counts and recaps.** Follow these steps in order:

1. **Save a backup.** In your current Pixel Disc: Settings → General → Backup & restore → **Save as file**. Choose **Downloads**, and wait until you see **Backup saved**.
   Use only *Save as file*. Backups made with "Back up now" or automatically can be deleted together with the app.
2. **Check the file.** Open your Files app → Downloads. `PixelDiscBackup-….zip` must be there. **Open it:** you should see `library_index.json`, and `playlists.json` if you have playlists. (Android sometimes shows the size as "0 B" even when the file is fine, so opening it is the real check.) **Copy it to a second place** too (Drive, PC or another phone). If anything looks wrong, **stop and don't uninstall**.
3. **Download** `PixelDisc-v1.1.2.apk` from the [releases page](https://github.com/reophyva/pixel-disc-releases/releases/latest).
4. **Uninstall** the old Pixel Disc.
5. **Install** the new one and finish the setup **without** restoring. Allow music access, choose the same music folders, and wait until your songs appear.
6. **Restore.** Settings → General → Backup & restore → **Restore from backup…**, and pick your file. Wait for **Backup restored**. Then close Pixel Disc completely and open it again.
7. **Check** your playlists, favorites and Stats. **Keep the backup file** until everything looks right. Future updates work normally from here.

**Says "App not installed"?** Pixel Disc is still installed somewhere else, such as Secure Folder or a work profile. Back it up and remove it there too.
**Says "Couldn't read that backup"?** Don't change anything and keep the file. Try your second copy.

**Not in the backup:** your own playlist cover photos, lyrics files you opened by hand (keep the originals), your Anthropic API key, your music folders and your backup folder (**choose it again**, or automatic backups are saved inside the app). AI features and the daily update check are switched on again, and artist photos & bios off: change them in Settings if you like.

Please only download Pixel Disc from the [releases page](https://github.com/reophyva/pixel-disc-releases/releases/latest).

## Why did this happen?
Every Android app is signed with a private key, and a phone only accepts updates signed with that same key. The key used for Pixel Disc 1.0.0 to 1.1.1 was lost while setting up a device again, so those versions can't be updated. It wasn't hacked, as far as we know: nobody else is known to have it. From 1.1.2 on, Pixel Disc uses a new key, which is kept in a backup as well.

## How do I know the new app is genuine?
Download it only from [this releases page](https://github.com/reophyva/pixel-disc-releases/releases). Versions 1.1.2 and later are signed with this certificate:

```
SHA-256: 58:39:ad:76:2b:c5:25:f0:b6:94:f4:a8:97:a8:53:11:a1:78:b1:44:d8:b0:c5:93:b5:ea:d1:a9:7f:86:e3:b6
```

Questions? **[pixeldisc.support@gmail.com](mailto:pixeldisc.support@gmail.com)**
