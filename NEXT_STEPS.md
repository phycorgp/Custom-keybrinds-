# Implementation plan

1. Confirm the target Geode loader version and Android ABI.
2. Add a settings popup with key-capture controls.
3. Capture physical keyboard key-down / key-up events.
4. Map the selected key to the game's jump input while preserving press/release.
5. Persist settings and test on the user's exact Geometry Dash build.

Important: Android input dispatch and Geometry Dash's input path must be
verified before implementing hooks. Avoid guessing hook signatures.
