<div align="center">

<img src="docs/assets/mallow-mascot.png" width="160" height="160" alt="Mallow, a smiling marshmallow wearing music headphones" />

# mallow.

**Music feels good.**

An open-source desktop music player with a Windows-first focus.

[Build status](https://github.com/fe-de-ri-co/mallow/actions) · [Releases](https://github.com/fe-de-ri-co/mallow/releases) · [License](LICENSE)

</div>

> **Early development — 0.1.0 milestone.** Mallow is an independent fork of [Mochy Desktop](https://github.com/ryukeicii/Mochy-Desktop). The project is experimental, not ready for everyday use, and currently uses the original engine and interface. Windows compatibility is being tested; there is no stable Mallow release yet.

## About

Mallow aims to combine an expressive, modern listening experience with reliable desktop playback and a useful personal music library. Windows x64 is our first target. We are starting with the Rust-based Mochy Desktop engine, then progressively shaping Mallow's own identity and functionality.

The original desktop engine includes native GPU rendering, audio playback, local-file support and metadata, animated visual elements, and connections to external music and lyrics providers. These are inherited capabilities, not independently validated Mallow features. Provider availability and compatibility may vary.

## Roadmap

| Milestone | Goals |
| --- | --- |
| 0.1 | Establish a reproducible Windows x64 build and validate startup on real hardware |
| 0.2 | Improve graphics compatibility, diagnostics and playback stability |
| 0.3 | Separate application identity, settings and updates from the upstream app |
| 0.4 | Explore Mallow's own desktop interface and listening experience |
| 0.5 | Explore library improvements, metadata and workflow features for music enthusiasts |

This is a proposed roadmap, not a release schedule. Other platforms inherited from upstream are not currently Mallow's testing priority.

## Experimental Windows build

The development branch is [`dev/windows-x64`](https://github.com/fe-de-ri-co/mallow/tree/dev/windows-x64). Our dedicated [Windows x64 workflow](https://github.com/fe-de-ri-co/mallow/actions/workflows/mallow-windows-x64.yml) builds the original native player without changing its source.

When a run succeeds:

1. Open the successful run in [GitHub Actions](https://github.com/fe-de-ri-co/mallow/actions).
2. Download the artifact named **mallow-windows-x64-baseline**.
3. Extract the archive and review `BUILD-INFO.txt`, `SHA256.txt` and the included license.
4. Use the isolated test procedure below rather than launching into your existing Mochy profile.

Artifacts are temporary development builds, not signed installers or stable releases. The initial executable is named `Mallow-baseline-x64.exe`; its UI, data layout and updater still belong to the upstream implementation. Do not rely on the inherited updater for Mallow releases.

### Windows startup diagnostics

Close any running baseline instance before each test. Open PowerShell in the extracted artifact directory and use a separate data directory:

```powershell
$env:MOCHY_DATA_DIR = Join-Path $env:LOCALAPPDATA "MallowDev"
.\Mallow-baseline-x64.exe
```

If the window remains black, close it and try one of the following options at a time:

```powershell
.\Mallow-baseline-x64.exe --backend dx12
.\Mallow-baseline-x64.exe --backend vulkan
.\Mallow-baseline-x64.exe --software
```

DirectX 12 is already preferred by the inherited Windows graphics engine. The optional switches explicitly choose a backend or request a software adapter; availability depends on the system.

The inherited diagnostic log is located at:

```text
%LOCALAPPDATA%\MallowDev\Mochy\mochy.log
```

A new launch may rotate the previous log to `mochy.prev.log`. When reporting a problem, include the Windows version, GPU model, driver version, selected rendering mode and relevant log excerpts. Remove personal data and credentials before sharing logs.

## Build from source

Requirements for Windows development:

- Git
- [Rust](https://rustup.rs/) (stable toolchain)
- [Visual Studio C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with the Desktop development with C++ workload
- Internet access for the initial dependency download

```powershell
git clone --branch dev/windows-x64 https://github.com/fe-de-ri-co/mallow.git
cd mallow/native
rustup target add x86_64-pc-windows-msvc
cargo build --locked --release --target x86_64-pc-windows-msvc --bin mochy-native
```

The compiled executable is located at `native/target/x86_64-pc-windows-msvc/release/mochy-native.exe` relative to the repository root.

For development checks from the `native` directory:

```powershell
cargo check --locked
cargo test --locked
```

Some inherited integrations may require optional provider credentials. Never commit API keys, passwords or tokens.

## Contributing

We intend to keep changes focused and reviewable:

- Use a development branch and a pull request.
- Preserve upstream copyright and attribution notices.
- Document intentional behavior changes and test on Windows when relevant.
- Keep provider integrations compliant with applicable service terms.

The project remains open source and free. New features and visual changes will be introduced only after the baseline is working.

## Credits and acknowledgements

Mallow builds upon [Mochy Desktop](https://github.com/ryukeicii/Mochy-Desktop) and [Mochy Music](https://github.com/realidkroo/Mochy-Music). Thanks to their authors and contributors for the original design, playback, native graphics infrastructure and device integration work.

The original project also acknowledges the following open-source projects and contributors; Mallow retains these credits:

- [AutoEq](https://github.com/jaakkopasanen/AutoEq), [Inter](https://github.com/rsms/inter) (Rasmus Andersson).
- [wgpu](https://github.com/gfx-rs/wgpu), [winit](https://github.com/rust-windowing/winit), [cosmic-text](https://github.com/pop-os/cosmic-text), [taffy](https://github.com/DioxusLabs/taffy).
- [Symphonia](https://github.com/pdeljanov/Symphonia), [cpal](https://github.com/RustAudio/cpal), [resvg](https://github.com/linebender/resvg), [Lindera](https://github.com/lindera/lindera).
- [Tokio](https://github.com/tokio-rs/tokio), [reqwest](https://github.com/seanmonstar/reqwest), [lofty](https://github.com/Serial-ATA/lofty-rs), [rusqlite](https://github.com/rusqlite/rusqlite), [mdns-sd](https://github.com/keepsimple1/mdns-sd), [ring](https://github.com/briansmith/ring).

Inherited lyrics integrations acknowledge [Better Lyrics API](https://github.com/better-lyrics/api) by [Boidushya](https://github.com/boidushya), [LyricsPlus](https://github.com/ibratabian17/LyricsPlus) by Ibra Al Tabian, [SimpMusic Lyrics](https://github.com/maxrave-dev/SimpMusic) by maxrave-dev, [LRCLIB](https://github.com/tranxuanthang/lrclib) by tranxuanthang, [Unison Lyrics](https://github.com/better-lyrics/unison) and [lrc.red](https://lrc.red).

## License and disclaimer

Mallow is licensed under the [GNU General Public License v3.0](LICENSE), with existing upstream notices and third-party licenses preserved. The project is independent, unofficial and provided without warranty.

Mallow does not operate a music hosting or distribution service. Users are responsible for the lawful use of their local files and for complying with the terms of any external music services they connect to. Mallow is not endorsed by those services or their owners. Please support artists, musicians and other rights holders through authorized music services and purchases.

