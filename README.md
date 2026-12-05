# FlipDuo

FlipDuo is an LSPosed module for the cover screen on Xiaomi MIX Flip and MIX Flip 2. It adds controls for the cover launcher, notifications, per-app display settings and keyboards. Individual features depend on the firmware and module scopes you enable.

- Set the cover launcher grid, search installed apps and configure navigation and status controls.
- Choose the display mode and content size for each cover app.
- Keep the inner-screen keyboard when folding, or select a different one for the cover. Camera clearance can be enabled per keyboard, with separate sizing for each portrait orientation.

**Compatibility:** MIX Flip (`ruyi`) on HyperOS 3; MIX Flip 2 (`bixi`) on HyperOS 3 or 4. Requires a rooted device and a compatible LSPosed framework supporting libxposed API 101 or newer. These are target configurations; individual layout and touch behavior varies by firmware and keyboard.

**Installation:** Install the signed APK from Releases, enable FlipDuo in LSPosed, and grant the scopes for the features you use. Install updates over your existing `com.flipduo.module` installation to retain settings.

[Source and build instructions](https://github.com/lilyzhaun/flipduo) · [简体中文说明](https://github.com/lilyzhaun/flipduo/blob/main/README.zh-CN.md) · [Support](https://github.com/lilyzhaun/flipduo/issues)

See the [latest module release](https://github.com/Xposed-Modules-Repo/com.flipduo.module/releases/latest) for the signed APK. Each release links to its matching source tag in the [upstream release history](https://github.com/lilyzhaun/flipduo/releases), where the source and license notices for that version are available.
