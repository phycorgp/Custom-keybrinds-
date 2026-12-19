# Custom Keybinds (starter project)

Target: Geometry Dash 2.2 / Android, Geode.

This is a **source project starter**, not a compiled `.geode` mod.
It currently contains the Geode project structure and a load log only.
The Android keyboard event handling, key capture UI, and persistent
keybind application still need implementation and testing against the
exact Geode/Geometry Dash build.

## Build requirements
- Geode SDK matching the `geode` version in `mod.json`
- Android NDK
- Geode Android binaries for the device ABI (`android64` or `android32`)
- Geode CLI / CMake toolchain

Follow the official Geode Android build guide:
https://github.com/geode-sdk/docs/blob/main/getting-started/create-mod.md

Do not rename this ZIP to `.geode`: a `.geode` file is a compiled package.
