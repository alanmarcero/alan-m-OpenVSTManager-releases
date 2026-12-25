# OpenVST Manager

Desktop plugin manager for Alan Marcero's 38 audio plugins. Browse releases, read release notes, install VST3 and Audio Unit builds, and keep plugins up to date directly from GitHub Releases.

[Download the latest release](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins at alanmarcero.com/plugins](https://alanmarcero.com/plugins)

## Beta status

OpenVST Manager and the plugins it installs are in beta. Windows x64 VST3 builds are the primary prebuilt binaries right now; macOS and Linux builds are not always current across every plugin. Features and presets can change between releases.

![OpenVST Manager library in Light theme](docs/screenshots/library.png)

## Features

- Install VST3 plugins and available Audio Units directly from public GitHub Releases.
- Install all available plugins or update all installed plugins with one click, or pick an older release version.
- Search across all 38 plugins by name, category, description, or legacy alias (such as `openMaster`, `openEDMKick`, `OpenAM01`, or `OpenNL3`).
- Choose standard system/user plugin directories or a custom folder, and move or remove managed plugins cleanly.
- Switch between Light, Dark, and Cyberpunk themes from the main header.
- Browse cached releases and bundled UI previews offline with no account, subscription, or background service.

<details>
<summary>Dark, Cyberpunk, and Installed views</summary>

![Dark theme browsing OpenAM synthesizers](docs/screenshots/dark.png)
![Cyberpunk theme browsing hardware ROM emulators](docs/screenshots/cyberpunk.png)
![Installed plugins view](docs/screenshots/installed.png)

</details>

## Install OpenVST Manager

Windows: download and run the x64 setup EXE from the [latest release](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest). The build has no commercial publisher certificate, so SmartScreen may show a warning. Verify that you downloaded it from this repository before proceeding. Requires Windows 10 or later.

macOS: download the `arm64.dmg` (Apple Silicon) or `x64.dmg` (Intel) when published in the [latest release](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest), then drag OpenVST Manager into Applications. Builds are ad-hoc signed, not Apple-notarized, so macOS may require System Settings -> Privacy & Security -> Open Anyway after the first launch attempt. Requires macOS 13 or later. If macOS reports a downloaded build as damaged, verify its checksum against `SHA256SUMS.txt` before clearing quarantine for this app only:

```sh
xattr -dr com.apple.quarantine '/Applications/OpenVST Manager.app'
```

## Plugin folders and safety

| System | VST3 default | Audio Units |
| --- | --- | --- |
| macOS | `~/Library/Audio/Plug-Ins/VST3` | `~/Library/Audio/Plug-Ins/Components` |
| Windows | `%LOCALAPPDATA%/Programs/Common/VST3` (default) or `C:\Program Files\Common Files\VST3` | Not supported |
| Linux | `~/.vst3` | Not supported |

Open Settings inside the app to choose a standard folder or pick a custom path. Make sure your DAW scans the chosen VST3 folder, close your DAW before replacing plugins, and rescan afterward. The manager never requests administrator elevation.

Existing unmanaged plugins are shown separately and are never overwritten or removed unless you confirm. Downloads are verified against GitHub's SHA-256 digests, archive extraction rejects symlinks and unsafe paths, and replacements use staged rollback with installation receipts and crash recovery.

## Included catalog (38 plugins)

Download availability depends on each repository's published releases and your platform. Every `OpenAM-*` instrument comes pre-loaded with Alan Marcero's default patch banks; several hardware-level emulators also play out of the box via built-in standalone engines or bundled firmware, while others require user-supplied firmware ROMs (see each repository README for ROM setup).

### Drums and effects (13)

| Plugin | Category | Summary | Releases |
| --- | --- | --- | --- |
| `openEDMDelay` | Delay | Beat-synced 8-tap delay with five modes, ducking, and glitch FX | [openEDMDelay-releases](https://github.com/alanmarcero/openEDMDelay-releases) |
| `openWallLimiter` | Mastering | Five-character brickwall limiter with filters, true-peak guard, and LUFS metering | [openWallLimiter-releases](https://github.com/alanmarcero/openWallLimiter-releases) |
| `openGlitchFX` | Creative | Beat-synced 32-step glitch sequencer for stutters, slices, tape stops, and pitch shifts | [openGlitchFX-releases](https://github.com/alanmarcero/openGlitchFX-releases) |
| `openEDMFilter` | Filter | Dual multimode filters with tempo-synced modulation, envelope followers, and drive | [openEDMFilter-releases](https://github.com/alanmarcero/openEDMFilter-releases) |
| `openKicker` | Instrument | 12-model tuned kick drum synth across Kick and Effects pages with note-snapped 3-band EQ, velocity HP/LP filters, and Beat-4 reverse | [openKicker-releases](https://github.com/alanmarcero/openKicker-releases) |
| `openFruit` | Instrument | 16-track drum sampler and step sequencer with Song mode, 4 pattern pages, key tuning, and root-tone browser | [openFruit-releases](https://github.com/alanmarcero/openFruit-releases) |
| `openClapper` | Instrument | Tuned EDM/Trance clap synth with multi-burst flam, distortion, and gated reverb | [openClapper-releases](https://github.com/alanmarcero/openClapper-releases) |
| `openSmacker` | Instrument | Tunable snare, tom, bell, and rim percussion synth with modal shells, nonlinear wires, and 56 presets | [openSmacker-releases](https://github.com/alanmarcero/openSmacker-releases) |
| `openHatter` | Instrument | Tunable spun-bronze and air hi-hat synth with 10-model air engine, modal bronze shell resonators, pitch-tracking stick strikes, and gated shimmer reverb | [openHatter-releases](https://github.com/alanmarcero/openHatter-releases) |
| `openSausage` | Creative | Saturation, reverb, pitch rise, and stereo width processor | [openSausage-releases](https://github.com/alanmarcero/openSausage-releases) |
| `openDucker` | Dynamics | Host-synced, MIDI, and audio-triggered rhythmic ducking with 16 editable curves | [openDucker-releases](https://github.com/alanmarcero/openDucker-releases) |
| `openTunerEQ` | Equalizer | Five-band musical equalizer with note tuning, chromatic snapping, and spectrum display | [openTunerEQ-releases](https://github.com/alanmarcero/openTunerEQ-releases) |
| `openBassSpace` | Mastering | Dual-band crossover stereo width shaper with low-end mono tightening and upper-band stereo expansion | [openBassSpace-releases](https://github.com/alanmarcero/openBassSpace-releases) |

### Clean-room synthesizers (7)

Pre-loaded with Alan Marcero's patch banks. No external ROM dumps required.

| Plugin | Hardware reference | Summary | Releases |
| --- | --- | --- | --- |
| `OpenAM-01` | SH-01A | 24-voice polysynth with 64-patch SH-01A bank, Analog Unison, arpeggio, 100-step sequencer, and `.PRM` loading | [OpenAM-01-releases](https://github.com/alanmarcero/OpenAM-01-releases) |
| `OpenAM-08` | JP-08 | Dual-part 24-voice polysynth with JP-08 patch bank, Analog Unison, choruses, sequencer, and `.PRM` backup loading | [OpenAM-08-releases](https://github.com/alanmarcero/OpenAM-08-releases) |
| `OpenAM-SP` | Slim Phatty | Monosynth with optional poly mode, 100-patch bank, Analog Unison, arpeggiator, and SysEx load/save | [OpenAM-SP-releases](https://github.com/alanmarcero/OpenAM-SP-releases) |
| `OpenAM-R2` | Prophet Rev2 / '08 | Bi-timbral polysynth with 128-patch Prophet '08 bank, Analog Unison, and Prophet '08/Rev2 SysEx support | [OpenAM-R2-releases](https://github.com/alanmarcero/OpenAM-R2-releases) |
| `OpenAM-NL3` | Lead 3 | Clean-room VA/FM/morphing synth with 256 pre-loaded patches, Dual & Analog Unison, and four Morph groups | [OpenAM-NL3-releases](https://github.com/alanmarcero/OpenAM-NL3-releases) |
| `OpenAM-DM12` | DeepMind 12 | 36-voice analog polysynth with 5 banks (640 preset slots), front-panel Analog Unison, dual DCOs, 12/24 dB ZDF VCF, and 8-slot mod matrix | [OpenAM-DM12](https://github.com/alanmarcero/OpenAM-DM12) |
| `OpenAM-ATC1` | ATC-1 | Analog synth with 4 switchable filter cartridges (`MINI`, `S.E.M.`, `303`, `2600`), multi-voice Analog Unison, `Alan M Bank A`, and 512 factory presets | [OpenAM-ATC1](https://github.com/alanmarcero/OpenAM-ATC1) |

### Hardware-level ROM emulators (16)

Open-source emulators executing hardware firmware on emulated CPUs and DSPs, pre-loaded with Alan Marcero's default patch banks. Supply your own legally dumped firmware ROMs per each repository README where required; `OpenAM-AlphaJuno2`, `OpenAM-JX8P`, `OpenAM-PSS680`, `OpenAM-SQ80`, and `OpenAM-TX81Z` also play out of the box via built-in standalone engines, and `OpenAM-VirusClassic` (OS 4.90 Build 061) and `OpenAM-VirusA` (OS 2.80 `v280g`) bundle their firmware directly.

| Plugin | Hardware emulated | Architecture | Repository |
| --- | --- | --- | --- |
| `OpenAM-NL3-HW` | Lead 3 | MC68331 + 6x DSP56362 running OS v1.20 + Analog Unison | [OpenAM-NL3-HW](https://github.com/alanmarcero/OpenAM-NL3-HW) |
| `OpenAM-NL1` | Lead 1 | MC68331 + up to 3x DSP56002 running v2.70 + Analog Unison | [OpenAM-NL1](https://github.com/alanmarcero/OpenAM-NL1) |
| `OpenAM-ProphetVS` | Prophet VS | MC68000 OS r1.2 + I-625 oscillators + CEM3379 analog voices + Analog Unison | [OpenAM-ProphetVS](https://github.com/alanmarcero/OpenAM-ProphetVS) |
| `OpenAM-PSS480` | PSS-480 / 580 | 65C02 firmware + YM3420 2-op FM + YM3419 PCM drums | [OpenAM-PSS480](https://github.com/alanmarcero/OpenAM-PSS480) |
| `OpenAM-PSS680` | PSS-680 | 65C02 XE416D00 firmware + YM3420BF + YM3419B drums (standalone FM engine included) | [OpenAM-PSS680](https://github.com/alanmarcero/OpenAM-PSS680) |
| `OpenAM-Pulse` | Pulse / Pulse+ | Dual MC68HC11E1 in lockstep + 24 dB/oct ladder filter + Analog Unison | [OpenAM-Pulse](https://github.com/alanmarcero/OpenAM-Pulse) |
| `OpenAM-SX240` | SX-240 | Dual Intel 8031 + SYN-54 analog voices + triple-phase BBD + Analog Unison | [OpenAM-SX240](https://github.com/alanmarcero/OpenAM-SX240) |
| `OpenAM-SQ80` | SQ-80 | MC68B09E + ES5503 DOC + 8x CEM3379 analog voices + Analog Unison (standalone Cross-Wave engine included) | [OpenAM-SQ80](https://github.com/alanmarcero/OpenAM-SQ80) |
| `OpenAM-TX802` | TX802 | HD63B03Y + YM3609/YM2604 FM + live algorithm scope + PCM54HP | [OpenAM-TX802](https://github.com/alanmarcero/OpenAM-TX802) |
| `OpenAM-TX81Z` | TX81Z + DT-81Z | HD63B03XP + YM2414 OPZ FM, DT-81Z programmer, DX7 4-op banks (standalone zero-ROM engine included) | [OpenAM-TX81Z](https://github.com/alanmarcero/OpenAM-TX81Z) |
| `OpenAM-AN1x` | AN1x | H8/3002 + dual YSS236-F VOP3 synthesis DSPs + YSS233-F FX + Analog Unison | [OpenAM-AN1x](https://github.com/alanmarcero/OpenAM-AN1x) |
| `OpenAM-JX8P` | JX-8P + PG-800 | Dual HD6303R + Intel 8031 + IR3R05 analog voices + Analog Unison + PG-800 deck (standalone engine included) | [OpenAM-JX8P](https://github.com/alanmarcero/OpenAM-JX8P) |
| `OpenAM-AlphaJuno2` | Alpha Juno-2 + PG-300 | Intel 8032 + MB87123 DCO + IR3R05 VCF/VCA + Analog Unison + PG-300 deck (standalone engine included) | [OpenAM-AlphaJuno2](https://github.com/alanmarcero/OpenAM-AlphaJuno2) |
| `OpenAM-QS61` | QS6.1 | Hitachi H8/510 + SG, FX, and Keyscan ASICs + HD44780 LCD | [OpenAM-QS61](https://github.com/alanmarcero/OpenAM-QS61) |
| `OpenAM-VirusClassic` | Virus Classic Keyboard | SAB 80C535-N + DSP56362 + Analog Unison, 1,024 Singles + 128 Multis; ROM bundled (OS 4.90 Build 061) | [OpenAM-VirusClassic](https://github.com/alanmarcero/OpenAM-VirusClassic) |
| `OpenAM-VirusA` | Virus A Keyboard | SAB 80C535-N + DSP56303 + Analog Unison, two Alan M banks + 256 factory Singles + 128 Multis + Demo Song; ROM bundled (OS 2.80 v280g) | [OpenAM-VirusA](https://github.com/alanmarcero/OpenAM-VirusA) |

### Winamp Classic ports (2)

See each repository README for provenance and usage terms.

| Plugin | Category | Summary | Releases |
| --- | --- | --- | --- |
| `Winamp Classic Equalizer` | Equalizer | Ten-band equalizer with 4Front EQ10 and Constant-Q modes | [winamp-classic-equalizer-vst-releases](https://github.com/alanmarcero/winamp-classic-equalizer-vst-releases) |
| `Winamp Classic Visualizer` | Analyzer | Classic spectrum analyzer and oscilloscope display plugin | [winamp-classic-visualizer-vst-releases](https://github.com/alanmarcero/winamp-classic-visualizer-vst-releases) |

## Credits

Built with a similar workflow to [The Usual Suspects Plugin Manager](https://theusualsuspects.io/downloads/plugin-manager). OpenVST Manager is MIT licensed; individual plugins retain their own licenses and usage terms.
