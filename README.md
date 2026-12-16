# WGAnalyzer-releases

Public release channel for the **WG Analyzer Engine**: the shared BPM, key and tuning library that WG Productions apps use (`WGAnalyzer.dll` for Windows, `WGAnalyzer.dylib` for macOS). This is not the WG Analyzer VST3 spectrum analyzer.

WG apps check this repo for new versions. They install a library only if its Ed25519 `.sig` verifies against the key built into the app. Since v1.0.4 the engine gives full results only to callers code-signed by WG Productions.

The engine is proprietary. These builds are published so WG apps can update them; they are licensed only for use by WG Productions apps.
