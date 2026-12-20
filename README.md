<p align="center"><img src="wavecheck-icon.png" width="112" alt="WaveCheck icon"></p>
<h1 align="center">WaveCheck</h1>
<p align="center"><b>Catches fake lossless. Research-grade, fully offline.</b></p>
<p align="center">Audio Quality Analyzer · Windows 10/11 · x64 · ~7 MB · Free for personal use</p>
<p align="center"><a href="https://github.com/tapatchUSA/WaveCheck/releases/latest"><b>⬇ Download WaveCheck 1.0.9</b></a> &nbsp;·&nbsp; <a href="https://tapatch.com/tools/wavecheck/">tapatch.com/tools/wavecheck</a></p>

<p align="center">
<img src="screenshots/wavecheck-v1.0.6-fake-lossless.png" alt="WaveCheck — A FLAC made from an MP3 gets the verdict Fake lossless"><br>
<img src="screenshots/wavecheck-v1.0.6-spectrogram.png" alt="WaveCheck — Zoomed spectrogram: nothing above 16.6 kHz" width="49%"> <img src="screenshots/wavecheck-v1.0.6-scan.png" alt="WaveCheck — Folder scan sorted worst first, with the fakes selected" width="49%"><br>
<img src="screenshots/wavecheck-v1.0.6-charts.png" alt="WaveCheck — Spectrum and spectrogram of a fake FLAC" width="49%"> <img src="screenshots/wavecheck-v1.0.6-fake-hires.png" alt="WaveCheck — A 96 kHz file upsampled from CD quality: Fake hi-res" width="49%"><br>
<img src="screenshots/wavecheck-v1.0.6-tooltip.png" alt="WaveCheck — Hover over any number to see what it means" width="49%"> <img src="screenshots/wavecheck-v1.0.6-studio-master.png" alt="WaveCheck — A real 96 kHz master scores 100 (Ember theme)" width="49%"><br>
<img src="screenshots/wavecheck-v1.0.6-home.png" alt="WaveCheck — Home" width="49%">
</p>

> Built because most 'lossless' libraries hide a few upscaled fakes — and most tools that catch them either upload your music or charge for it. WaveCheck does neither.

## What it does

WaveCheck is a forensic audio quality analyzer for Windows. It decodes a file in pure Rust (no FFmpeg), measures it to broadcast spec, and tells you at a glance whether it's a genuine master or an upscaled fake. Spectral-cutoff-vs-Nyquist detection exposes MP3s renamed to FLAC; ITU-R BS.1770-4 / EBU R128 loudness, 4× oversampled true-peak, bit-depth utilisation, stereo correlation, and an STFT spectrogram fill in the full forensic picture. Scan a whole library in parallel, sort and search the results, then triage with rubber-band select and bulk move / delete. Everything runs 100% offline — your audio never leaves the machine, and analysis never modifies a file.

[![Watch on YouTube](https://img.youtube.com/vi/9rsL8NZ600Q/hqdefault.jpg)](https://www.youtube.com/watch?v=9rsL8NZ600Q)

## Features

Packed with research-grade DSP. Here are the highlights.

**🕵️ Fake-lossless detector**  
Maps the real spectral cutoff against Nyquist. A FLAC that dies at 16 kHz is an upsampled MP3 — flagged with a 'lossless masquerade' note. Catches the renames every fake library is full of.

**📊 Spectrum + spectrogram**  
A 2048-pt Hann FFT spectrum plus a full STFT heatmap. Click either to blow it up full-window with drag-to-pan and scroll-to-zoom. The flat black shelf above a cutoff is unmistakable.

**🔊 Broadcast loudness**  
ITU-R BS.1770-4 K-weighting and EBU R128 integrated LUFS + loudness range, locked to the libebur128 reference coefficients. Per-channel, surround-aware, LFE-excluded.

**📈 4× true-peak**  
Polyphase Kaiser-windowed-sinc oversampling catches inter-sample peaks that clip a DAC even when the raw sample peak reads under 0 dBFS.

**🧬 Forensic fingerprints**  
Real bit-depth utilisation vs declared, per-window L/R correlation, DC offset, clipping, bit-rot, and an audio SHA-256 that ignores container repacks and tag edits.

**🗂️ Parallel folder scan**  
Rayon-parallel scan of a whole library. Sort by any of 15 fields, search by name / format / verdict, rubber-band select, and bulk move / delete or export to CSV / JSON.

**🎚️ DSD + every common format**  
WAV / AIFF / CAF, FLAC / ALAC, MP3 / AAC / Vorbis / Opus, Matroska — plus pure-Rust DSD (.dsf / .dff) decoding. No FFmpeg, no external runtime.

**🔒 100% offline + read-only**  
No network, no telemetry, no uploads. Analysis opens every file read-only and throws the samples away when done — it never alters the file you point it at.

## Limitations

- Patent-encumbered and niche formats with no production-quality pure-Rust decoder are detected and reported rather than guessed at — WMA, Musepack, Monkey's Audio (APE), TTA, WavPack, MPEG-4 ALS, and DST-compressed DSD. Transcode those to FLAC or WAV to analyze them. DSD (.dsf / .dff) decoding is verified against generated test signals; sanity-check the first few real files against a known-good source.

## What's new in 1.0.9

- Same font and text sizes as the other TAPATCH apps, so most text is a little bigger
- New UI size in Settings → Size and window: text, buttons and panels get bigger or smaller together (60–200%). Ctrl + and Ctrl − work too, Ctrl 0 goes back to 100%
- The window opens where you left it, on the same screen and at the same size. Or pick Full screen under When the window opens
- File path boxes are readable on ARCTIC and other light themes: before, they stayed black under dark text

Release notes for every version are on the [Releases](https://github.com/tapatchUSA/WaveCheck/releases) page and in [release-notes/](release-notes/).

## Install

1. Download **WaveCheck-Setup-1.0.9.exe** from the [latest release](https://github.com/tapatchUSA/WaveCheck/releases/latest) or from [tapatch.com](https://tapatch.com/tools/wavecheck/).
2. Run it. The installer and the app come in 10 languages.
3. Accept the Terms of Service on first launch.

Windows may show a SmartScreen warning for new downloads. Click **More info → Run anyway**.

Or with [Scoop](https://scoop.sh):

```powershell
scoop bucket add tapatch https://github.com/tapatchUSA/packages
scoop install tapatch/wavecheck
```

## All versions

| Version | Released | Installer | VirusTotal | SHA-256 |
|---|---|---|---|---|
| [1.0.9](https://github.com/tapatchUSA/WaveCheck/releases/tag/v1.0.9) | 2026-11-27 | [WaveCheck-Setup-1.0.9.exe](https://github.com/tapatchUSA/WaveCheck/releases/download/v1.0.9/WaveCheck-Setup-1.0.9.exe) | [0 / 68](https://www.virustotal.com/gui/file/5ffaeace044807df203522d9352b52aadac2f5baf3bfc2d81cb1d89845ce1adf/detection) | `5ffaeace044807df…` |
| [1.0.8](https://github.com/tapatchUSA/WaveCheck/releases/tag/v1.0.8) | 2026-11-11 | [WaveCheck-Setup-1.0.8.exe](https://github.com/tapatchUSA/WaveCheck/releases/download/v1.0.8/WaveCheck-Setup-1.0.8.exe) | [0 / 69](https://www.virustotal.com/gui/file/9035329fd1c3403d449e55a2885c3cd1fa4bc88e58b152ae20926e527e147cc8/detection) | `9035329fd1c3403d…` |
| [1.0.7](https://github.com/tapatchUSA/WaveCheck/releases/tag/v1.0.7) | 2026-11-07 | [WaveCheck-Setup-1.0.7.exe](https://github.com/tapatchUSA/WaveCheck/releases/download/v1.0.7/WaveCheck-Setup-1.0.7.exe) | [1 / 70](https://www.virustotal.com/gui/file/13c9d8f86f5769eeb3a50d541d96db3acc1d025ffe2f6613558fa9b2f8f65703/detection) | `13c9d8f86f5769ee…` |
| [1.0.6](https://github.com/tapatchUSA/WaveCheck/releases/tag/v1.0.6) | 2026-11-07 | [WaveCheck-Setup-1.0.6.exe](https://github.com/tapatchUSA/WaveCheck/releases/download/v1.0.6/WaveCheck-Setup-1.0.6.exe) | [1 / 71](https://www.virustotal.com/gui/file/d1122e62f069da1b6828474053ae17f565b58a16e07a16e4fb208ed05fc8c8be/detection) | `d1122e62f069da1b…` |
| [1.0.5](https://github.com/tapatchUSA/WaveCheck/releases/tag/v1.0.5) | 2026-11-05 | [WaveCheck-Setup-1.0.5.exe](https://github.com/tapatchUSA/WaveCheck/releases/download/v1.0.5/WaveCheck-Setup-1.0.5.exe) | [1 / 71](https://www.virustotal.com/gui/file/aa50e1d19cbe3ab6834bd3c83700f3e7fd6321515ce3a0b39485d858aadfae6d/detection) | `aa50e1d19cbe3ab6…` |
| [1.0.4](https://github.com/tapatchUSA/WaveCheck/releases/tag/v1.0.4) | 2026-10-17 | [WaveCheck-Setup-1.0.4.exe](https://github.com/tapatchUSA/WaveCheck/releases/download/v1.0.4/WaveCheck-Setup-1.0.4.exe) | [0 / 71](https://www.virustotal.com/gui/file/1552c83989d298bf4d5ad19b2ad449d80d77675d6083a63ca7ad98b6588ea21c/detection) | `1552c83989d298bf…` |
| [1.0.3](https://github.com/tapatchUSA/WaveCheck/releases/tag/v1.0.3) | 2026-10-01 | [WaveCheck-Setup-1.0.3.exe](https://github.com/tapatchUSA/WaveCheck/releases/download/v1.0.3/WaveCheck-Setup-1.0.3.exe) | [0 / 71](https://www.virustotal.com/gui/file/66645d64c5d16cf30958ee5b8600eb72a08ef4a6bf4182376f4b45b9fc005c54/detection) | `66645d64c5d16cf3…` |
| [1.0.2](https://github.com/tapatchUSA/WaveCheck/releases/tag/v1.0.2) | 2026-09-30 | [WaveCheck-Setup-1.0.2.exe](https://github.com/tapatchUSA/WaveCheck/releases/download/v1.0.2/WaveCheck-Setup-1.0.2.exe) | [0 / 71](https://www.virustotal.com/gui/file/2743474b0d380cbabcb0cab6e8fb49e2a488b17cb8f5fb4ba8884672680fd0b7/detection) | `2743474b0d380cba…` |
| [1.0.1](https://github.com/tapatchUSA/WaveCheck/releases/tag/v1.0.1) | 2026-09-20 | [WaveCheck-Setup-1.0.1.exe](https://github.com/tapatchUSA/WaveCheck/releases/download/v1.0.1/WaveCheck-Setup-1.0.1.exe) | [0 / 71](https://www.virustotal.com/gui/file/039331b36e71d9360f781418af706a6386757f0a3c9a3e2547e091b2cf3f6a5e/detection) | `039331b36e71d936…` |
| [1.0.0](https://github.com/tapatchUSA/WaveCheck/releases/tag/v1.0.0) | 2026-09-16 | [WaveCheck-Setup-1.0.0.exe](https://github.com/tapatchUSA/WaveCheck/releases/download/v1.0.0/WaveCheck-Setup-1.0.0.exe) | [0 / 71](https://www.virustotal.com/gui/file/790513c90cd98609ad9992e6d810ea08f6287e22d6cad7523447adabf86c067a/detection) | `790513c90cd98609…` |

## Security

Every installer is scanned on VirusTotal before release. WaveCheck 1.0.9: **0 / 68** engines flag it · [view report](https://www.virustotal.com/gui/file/5ffaeace044807df203522d9352b52aadac2f5baf3bfc2d81cb1d89845ce1adf/detection)

**SHA-256**
```
5ffaeace044807df203522d9352b52aadac2f5baf3bfc2d81cb1d89845ce1adf
```

## Built with

Rust · egui · eframe · Symphonia · rustfft · rayon

## License

Free for personal use. Business or commercial use needs a separate commercial license, which can't be bought online yet: email support@tapatch.com. Full terms: [tapatch.com/terms/software](https://tapatch.com/terms/software/). Summary: [LICENSE](LICENSE).

This repository holds the official installers and release notes.

---

**[tapatch.com](https://tapatch.com)**: small tools, serious quality. Built solo, shipped with care.
