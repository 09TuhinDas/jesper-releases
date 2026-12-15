# Jesper — Mac app downloads

Releases of the Jesper CRM app for macOS. This repo holds only the app downloads;
the source code is private. New releases are published here automatically, and
installed copies of Jesper find them through **Check for updates**.

## Download

Open the [latest release](https://github.com/09TuhinDas/jesper-releases/releases/latest) and download the `.dmg` for your Mac
(Apple menu → About This Mac):

| Your Mac | Download |
|---|---|
| Chip: Apple M1, M2, M3, M4 … | `Jesper-<version>-arm64.dmg` |
| Processor: Intel | `Jesper-<version>-x64.dmg` |

The `.zip`, `.blockmap` and `latest-mac.yml` files are used by the in-app updater; you don't need them.

## Install

1. Open the `.dmg` and drag **Jesper** into **Applications**.
2. The app is not signed with an Apple Developer ID, so macOS may say it is "damaged". It isn't. In **Terminal**, run:

   ```bash
   sudo xattr -cr /Applications/Jesper.app
   codesign --force --deep --sign - /Applications/Jesper.app
   ```

3. Open Jesper.

Repeat step 2 after each new version you install.
