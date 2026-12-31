<div align="center">

# 💬 SuperSubtitler

**English** · [Deutsch](README.de.md)

### Drop a video, get clean subtitles back: automatic speech-to-subtitle, drag-and-drop.

**Automatic subtitle generator with faster-whisper, for Windows. International, GPU-accelerated, one EXE.**
*Free for everyone, at home or at work — open source under the [GPLv3](#-license).*
Subtitles appear **only while someone is speaking** — no subtitles stuck on screen during silence.

*Powered by [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and [FFmpeg](https://ffmpeg.org), which do the actual speech recognition and audio work. SuperSubtitler is the automation, language logic and safety layer around them.*

[![Windows x64](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D6?logo=windows)](#-requirements)
[![GPU CUDA](https://img.shields.io/badge/GPU-CUDA%20%2B%20CPU%20fallback-76B900?logo=nvidia)](#-requirements)
[![faster-whisper](https://img.shields.io/badge/engine-faster--whisper-blue)](https://github.com/SYSTRAN/faster-whisper)
[![Made with Go](https://img.shields.io/badge/Made%20with-Go-00ADD8?logo=go)](MANUAL.md#-building-from-source)
[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-blue)](#-license)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/burnersen)

**[⬇️ Download the latest release](https://github.com/burnersen/SuperSubtitler/releases/latest)** · **[🌐 Website](https://tech.burnersen.de/en/tools/supersubtitler-en/)** · **[🔏 Code signing policy](CODE_SIGNING.md)** · **[☕ Buy me a coffee](https://ko-fi.com/burnersen)**

<sub>🇩🇪 Auf Deutsch: [tech.burnersen.de/tools/supersubtitler](https://tech.burnersen.de/tools/supersubtitler/)</sub>

<img src=".github/screenshot.png" alt="The SuperSubtitlerGUI window (version 0.4.3) translating German episodes to English: files with language and live progress, the options on the right, SuperSubtitler's own log at the bottom" width="840">

*SuperSubtitlerGUI at work: German episodes being translated to English, with progress per file and every option one click away. The window itself (its real page) with made-up sample files; [dark theme](.github/screenshot-dark.png).*

</div>

> 💜 **Using SuperSubtitler and happy with it?** A ⭐ on GitHub is the easiest way to let me know,
> and it does more than you'd think: stars are how small projects like this one qualify for
> free code signing, which makes the Windows warning go away for everyone. Or
> [tell me what you use it for](https://github.com/burnersen/SuperSubtitler/issues/new), I read every message.
> Thanks for being here!

## ✨ What it does

- 🔇 **No sticky subtitles:** a line shows up only while someone speaks and disappears in the silence.
- 🌍 **Every language stays its own**, or `-translate` to English, or `-to:de` for subtitles in your language as an extra track.
- ⚡ **Fast on an NVIDIA GPU** (a 1h45 film in about 80 seconds), automatic fallback to the processor.
- 🎚️ **Multi-track aware**, MKV or MP4, merge mode, speaker changes, SRT cleaner. Runs offline, your audio never leaves your PC.

## ⚡ 30 seconds, no manual

1. Download `SuperSubtitler.exe`, a single file with nothing to install — and, if you prefer a window, `SuperSubtitlerGUI.exe` into the same folder.
2. Drag a video or audio file (or a whole folder) onto it.
3. Done. You get a `Movie.<lang>.srt` next to it **and** a `Movie.subbed.mkv` with the subtitle track built in (or a `Movie.subbed.mp4` with `-mp4`).

On first run SuperSubtitler sets itself up automatically: it downloads FFmpeg, a self-contained Python, the faster-whisper engine and the speech models — no installs, no PATH fiddling, no Python knowledge needed. Every download shows its progress (MB, speed); `-setup` does all of it in one go without processing a file. After that, everything runs offline and locally; your audio never leaves your machine.

---

## 🖥️ Prefer a window?

**SuperSubtitlerGUI** (in [`gui/`](gui/README.md)) puts all of this behind buttons: drag and drop, tick boxes for audio tracks, one-click language questions, live progress per file and on the taskbar, Merge and Split pages, and a Settings page built from the config file itself (with "Restore defaults"). It drives the unchanged `SuperSubtitler.exe` — same engine, same results.

---

## 💻 Requirements

- Windows 10/11 x64
- An NVIDIA GPU makes it much faster (CUDA libraries are auto-installed); **without one it automatically falls back to the CPU** (slower, but works)
- FFmpeg, Python and the speech models are downloaded automatically on first run (a few GB, once, cached next to the EXE)
- First run reaches `github.com` (this project's runtime mirror); only if the mirror is unreachable also `python.org`, `pypi.org` and `huggingface.co`

---

## 🛡️ Windows SmartScreen / antivirus warnings

Windows or your antivirus may warn you the first time you run `SuperSubtitler.exe`. The honest reason: **the EXE is not code-signed yet.** Signing certificates cost hundreds of euros per year, and this is a free hobby project with zero income. Free code signing through the [SignPath Foundation](https://signpath.org) is planned and already prepared, as soon as SuperSubtitler is known well enough to qualify; see the [code signing policy](CODE_SIGNING.md). Until then, unsigned Go binaries are frequent false-positive targets, and all I can do is be transparent.

Every release is built by GitHub Actions from this repository ([release workflow](.github/workflows/release.yml)), never on a private PC.

You don't have to trust me blindly:

- **Scan it:** upload the EXE to [VirusTotal](https://www.virustotal.com) before running it.
- **Read it:** the complete source code is right here in this repository.
- **Build it yourself:** clone, run `build.bat`, done. Every release page also offers the exact source of that version as a download.

If SmartScreen blocks the start: click **"More info" → "Run anyway"**.

---

## 📖 More

**[Full guide](MANUAL.md):** all features in detail, the tested runtime, language handling, every command line flag, merge mode, configuration, building from source and the story behind it.

## ☕ Support

SuperSubtitler is free and made in my spare time. If it helped you, a ⭐ or a [coffee on Ko-fi](https://ko-fi.com/burnersen) is very welcome, but completely optional. Found a bug? [Open an issue](https://github.com/burnersen/SuperSubtitler/issues) with the console output.

## ⚠️ Disclaimer

SuperSubtitler is free hobby software, provided "as is", without any warranty, at your own risk. Automatic subtitles and translations can be wrong; check them before you rely on them. As far as the law allows, the author is not liable for any damages or data loss. See sections 15 and 16 of the [license](LICENSE).

## 📜 License

SuperSubtitler — the console tool and the window in [`gui/`](gui/) — is free software under the [GNU General Public License, version 3](LICENSE) — that version only (`GPL-3.0-only`).

- **Use it:** Anyone may use SuperSubtitler free of charge, at home or at work, and read, change and share its source code.
- **The one condition:** Whoever passes on SuperSubtitler or parts of it — unchanged, changed or built into a program of their own — must include the complete source code and pass everything on under the same license. A closed, paid product with SuperSubtitler inside is therefore not possible.
- **Free of charge:** SuperSubtitler is and stays free. The official source is [github.com/burnersen/SuperSubtitler](https://github.com/burnersen/SuperSubtitler) — anyone asking money for SuperSubtitler is selling you what you can get here for free.

Versions up to and including 0.1.0 were released under the PolyForm Noncommercial License 1.0.0; from 0.2.0 on, SuperSubtitler is under the GPLv3.

### Code signing and privacy

What is signed, who approves it and what SuperSubtitler downloads (the runtime on first run, and the window's update check): [code signing policy](CODE_SIGNING.md). Your videos never leave your PC. To uninstall, delete the folder; nothing is written to the registry.

### Third-party components

The exes are built with these Go libraries. Each keeps its own license, and all of them are compatible with the GPLv3:

- **MIT License:** [pterm](https://github.com/pterm/pterm) with [atomicgo/cursor](https://github.com/atomicgo/cursor), [atomicgo/keyboard](https://github.com/atomicgo/keyboard) and [atomicgo/schedule](https://github.com/atomicgo/schedule), [gookit/color](https://github.com/gookit/color), [lithammer/fuzzysearch](https://github.com/lithammer/fuzzysearch), [mattn/go-runewidth](https://github.com/mattn/go-runewidth), [rivo/uniseg](https://github.com/rivo/uniseg), [xo/terminfo](https://github.com/xo/terminfo); for the window [Wails](https://github.com/wailsapp/wails) and its libraries
- **Apache License 2.0:** [containerd/console](https://github.com/containerd/console)
- **BSD 3-Clause License:** the [Go standard library](https://go.dev/LICENSE) and [golang.org/x/sys](https://github.com/golang/sys), [x/term](https://github.com/golang/term), [x/text](https://github.com/golang/text)

Their copyright notices and full license texts are in the repositories linked above.

### Engines & attribution

SuperSubtitler does **not** bundle these; it downloads or invokes them:

- **faster-whisper** — speech recognition engine by [SYSTRAN](https://github.com/SYSTRAN/faster-whisper) (MIT), installed via pip on first run. It runs OpenAI's **Whisper** models (MIT).
- **FFmpeg** — all audio/video processing. SuperSubtitler uses its own lean build of FFmpeg 9.1 (LGPL 2.1 or later), compiled by [`.github/scripts/build_ffmpeg.sh`](.github/scripts/build_ffmpeg.sh) from the unmodified, signature-checked [FFmpeg](https://ffmpeg.org) source plus [zlib](https://zlib.net); both source archives are in the `runtime-v1` release next to the build. FFmpeg is a separate work by the FFmpeg project under its own license and is invoked as an external program. This software uses code of FFmpeg licensed under the [LGPLv2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).
- **Python** — the official python.org Windows embeddable build, downloaded on first run to host the engine.
- **MADLAD-400 3B** — translation (`-to`); model by [Google](https://huggingface.co/google/madlad400-3b-mt) (Apache 2.0), in a [CTranslate2 conversion](https://huggingface.co/santhosh/madlad400-3b-ct2), run with CTranslate2 (MIT).
- **pyannote segmentation 3.0** — finds the speaker changes (`-speakers`); model by [pyannote](https://huggingface.co/pyannote/segmentation-3.0) (MIT), in the ONNX conversion of [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), run with onnxruntime (MIT).

Python, pip, the Python packages, the Whisper and speaker model files and the FFmpeg build are mirrored in this repository's [`runtime-v1` release](https://github.com/burnersen/SuperSubtitler/releases/tag/runtime-v1). Their licences allow that (PSF, MIT, BSD, Apache 2.0, LGPL with the source alongside; the NVIDIA CUDA libraries under NVIDIA's licence, which allows redistribution with applications); the notices are listed there.
