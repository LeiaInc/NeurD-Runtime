# NeurD Runtime

Leia's 2D-to-3D conversion runtime. It turns ordinary video and images into depth and
multi-view content for Leia 3D displays, on the PC's GPU or NPU.

This repository publishes the NeurD runtime build that is **free on Leia displays**: it runs
its Leia models on a PC with a Leia 3D display connected and its LeiaSR runtime installed. On
any other machine it installs but does not start, and applications fall back to their own
converter.

## Releases

One GitHub release per version, each with a `SHA256SUMS` file:

- `NeurD-Runtime-<version>-leia-win64.exe`: Windows x64 installer, Authenticode-signed by
  **Leia, Inc.** Install silently with `/S`. It registers under `HKLM\SOFTWARE\LeiaInc\NeurD`.

Check every download against the release's `SHA256SUMS`.

## Requirements

- Windows 10/11 x64.
- A Leia 3D display, with LeiaSR runtime 1.39.0 or later
  ([LeiaSR Runtime](https://github.com/LeiaInc/LeiaSR-Runtime)).

## Use with DisplayXR

[DisplayXR](https://displayxr.org) uses NeurD through its Leia conversion provider. Installing
**DXR Leia Conversion** from the DisplayXR Dashboard's Components page installs this runtime
with it. Without NeurD, DisplayXR uses its open converter.

## Redistribution

Anyone may download the installers and redistribute them unmodified, including installing them
automatically from another product (for example, DisplayXR). The runtime binaries are
proprietary to Leia Inc.; all other rights reserved.

## Support

help@leiainc.com
