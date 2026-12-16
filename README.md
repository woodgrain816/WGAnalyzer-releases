# WGAnalyzer-releases

Public release channel for the **WG Analyzer Engine**: the shared BPM, key and tuning library that WG Productions apps use. This is not the WG Analyzer VST3 spectrum analyzer.

| Platform | File | Signed |
|---|---|---|
| Windows x64 | `WGAnalyzer.dll` | Authenticode (Investment Managing LLC) |
| macOS (Apple Silicon + Intel) | `WGAnalyzer.dylib` | Developer ID, notarized |
| Linux x86_64, glibc 2.34+ | `libWGAnalyzer.so` | WG Ed25519 |

WG apps check this repo for new versions and install a library only if its Ed25519 `.sig` verifies against the key built into the app. Since v1.0.4 the engine gives full results only to callers signed by WG Productions; on Linux, which has no operating-system code signing, that is a WG signature file (`<binary>.wgsig`) next to the app.

The engine is proprietary. These builds are published so WG apps can update them; they are licensed only for use by WG Productions apps.
