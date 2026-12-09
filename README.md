# Ferrix Releases

This repository only hosts the signed, notarized installers of Ferrix Ventures
apps (and the files those apps download, such as raaaw's face model), as
GitHub release assets. It holds no source code: the apps' code is private.

- Each app version is one release, tagged `<app>-v<version>` (for example
  `raaaw-v0.9.16`), with the installer attached. An asset is never replaced:
  a version's bytes are what its update signature covers.
- Only the newest version of each app is kept here. Older releases are
  deleted once a newer one is live.
- Files an app downloads at run time have their own release (for example
  `models-auraface-v1-fp16`), which the cleanup never touches. Each such
  release states the file's licence and origin.

Download the apps from their websites, for example https://raaaw.ferrix.ventures/download.
Installed apps update themselves through Sparkle, whose update feed points here
and whose EdDSA signature covers every installer.
