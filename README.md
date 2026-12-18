# Lich

Spectral wavetable synthesizer instrument with a lich above a spellbook as its interface: two wavetable oscillators with linear or spectral interpolation, eight warp modes, formant shift, comb, tilt and blur, SOUL DRAIN to smear, scatter or freeze the spectrum, two filters with three routings and a 4-slot mod matrix. Import or draw your own wavetables, export them, or drop any sample on the book to resynthesise it. 41 factory presets in 8 banks.

<img src="docs/screenshot.png" alt="Lich plugin window" width="720">

Free VST3 instrument for Windows by [n-f.pro](https://n-f.pro/tools/lich/). Requirements: Windows 10/11 x64; 64-bit DAW with VST3 instrument support or the Standalone x64 executable; Built with C++20 & JUCE.

## Download

| Version | Date | Files |
|---|---|---|
| [0.1.0](https://github.com/niobiumface/lich-vst/releases/tag/v0.1.0) (latest) | 2026-11-19 | [Lich-0.1.0-VST3.zip](https://github.com/niobiumface/lich-vst/releases/download/v0.1.0/Lich-0.1.0-VST3.zip) · [Lich-0.1.0-Standalone.exe](https://github.com/niobiumface/lich-vst/releases/download/v0.1.0/Lich-0.1.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/lich/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

```powershell
Expand-Archive .\Lich-0.1.0-VST3.zip -DestinationPath .
Copy-Item ".\Lich.vst3" "C:\Program Files\Common Files\VST3\" -Recurse
```

PowerShell as administrator, in the folder with the downloaded ZIP. Then rescan plugins in your DAW and load Lich as an instrument.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## License

GNU AGPL-3.0 – see [LICENSE](LICENSE).
