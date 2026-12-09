# raaaw releases

This repository only hosts the signed, notarized installers of raaaw, the Mac
photo app by Ferrix Ventures, and the face model raaaw downloads, as GitHub
release assets. It holds no source code: raaaw's code is private.

- Each raaaw version is one release, tagged `v<version>` (for example
  `v0.9.16`), with the installer `Raaaw-<version>.dmg` attached. Releases are
  immutable: an asset is never replaced, because a version's bytes are what
  its update signature covers.
- Only the newest version is kept. Older releases are deleted once a newer
  one is live.
- The face model has its own release, `models-auraface-v1-fp16`, which the
  cleanup never touches. AuraFace v1 is by fal, under the Apache License 2.0;
  that release states its origin and the change made (converted to Core ML,
  float16 weights), and the archive carries the licence and notice.

Download raaaw from https://raaaw.ferrix.ventures/download. Installed copies
update themselves through Sparkle; the update feed points here, and its EdDSA
signature covers every installer.
