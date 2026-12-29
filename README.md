<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/joanvisions/sovereign-toolkit"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/joanvisions/sovereign-toolkit/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/joanvisions/sovereign-toolkit/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="joanvisions/sovereign-toolkit star, fork and clone history" src="https://opensourceads.com/api/widget/joanvisions/sovereign-toolkit/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/joanvisions/sovereign-toolkit"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/joanvisions/sovereign-toolkit/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/joanvisions/sovereign-toolkit/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="joanvisions/sovereign-toolkit sponsor" src="https://opensourceads.com/api/widget/joanvisions/sovereign-toolkit/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/joanvisions/sovereign-toolkit/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/joanvisions/sovereign-toolkit/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/joanvisions/sovereign-toolkit/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">sovereign-toolkit</h1>

<p align="center">A Windows PC trainer for Europa Universalis V with a ducat editor, monarch power unlocker, and instant siege option.</p>

![Stars](https://img.shields.io/github/stars/joanvisions/sovereign-toolkit?style=social) ![Last commit](https://img.shields.io/github/last-commit/joanvisions/sovereign-toolkit) ![Issues](https://img.shields.io/github/issues/joanvisions/sovereign-toolkit)

## Introduction

This repository is a mirror of [CruelMarshal/Europa-Universalis-5-Trainer](https://github.com/CruelMarshal/Europa-Universalis-5-Trainer). The upstream project describes itself as a Windows PC trainer for *Europa Universalis V* that lets players experiment with the game without its usual resource constraints.

The tracked files in this repository are limited to a README, two SVG button images, and two metadata files. The trainer executable and its archive are distributed through the Releases page, not stored in the tracked tree.

Read the [Safety notes](#safety-notes) before running anything from this project.

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Compatibility](#compatibility)
- [Project structure](#project-structure)
- [Safety notes](#safety-notes)
- [Development](#development)
- [Contributing](#contributing)
- [Support](#support)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

According to the upstream README, the trainer:

- Runs on Windows and works with the running *Europa Universalis V* process.
- Offers three cheats: a ducat editor, a monarch power unlocker, and an instant siege action.
- Is controlled through a graphical window that shows values updating in real time.
- Does not require manual edits to game files, per the upstream description.

The project is intended for single-player experimentation. Using a trainer in multiplayer or against other people is outside what this README covers.

## Features

| Feature | Description |
|---------|-------------|
| Ducat editor | Add or remove any amount of ducats. |
| Monarch power unlocker | Adds administrative, diplomatic, and military points, as described upstream as "unlimited". |
| Instant siege | Finishes the current siege with one click. |
| Graphical interface | Left-panel selection of Ducat, Monarch Power, or Siege, with real-time value updates. |
| Process-based operation | Works with the running game rather than editing game files, per upstream. |

## Quick start / Installation

The trainer is not stored in this repository. Its archive is provided on the Releases page.

1. Open the [Releases page](https://github.com/joanvisions/sovereign-toolkit/releases).
2. Download the archive named `eu5-trainer-ducat-unlock.zip`.
3. Extract the archive to a folder of your choice.
4. Run `eu5-trainer-ducat-unlock.exe` as Administrator.

Verify the release source and file contents before you run the executable (see [Safety notes](#safety-notes)).

## Usage

1. Launch *Europa Universalis V*.
2. Start `eu5-trainer-ducat-unlock.exe` (as Administrator).
3. In the left panel, select the cheat you want: **Ducat**, **Monarch Power**, or **Siege**.
4. For ducats and monarch points, enter the amount to add. For sieges, click **Instant Siege** to finish the current siege.
5. Press **Apply** to inject the values into the game.
6. Changes take effect immediately. Repeat the steps as needed.

There are no command-line options documented upstream.

## Compatibility

- Upstream states it was tested on Windows 10 and Windows 11 (64-bit).
- The game must run in windowed or borderless mode.
- No other operating systems or game versions are documented.

## Project structure

```text
sovereign-toolkit/
├── README.md                          # Project documentation (this file)
├── media/
│   ├── button1.svg                    # SVG button image
│   └── button2.svg                    # SVG button image (used by upstream README)
└── metadata/
    ├── build_manifest_1794.log        # Build manifest log
    └── cache_blob_1794.tmp            # Temporary cache blob
```

The tracked tree contains no source code, build scripts, or test files. The purpose of the two files under `metadata/` is not documented in this repository.

## Safety notes

Please read these points before you download or run anything from this project:

- **The trainer runs elevated and attaches to a game process.** The upstream instructions say to run it as Administrator and to inject values into the running game. Only do this if you understand and accept that risk.
- **Verify the download.** The executable is not in the tracked files. Compare what you download against the upstream project and the release notes before running it.
- **Unexplained files.** `metadata/build_manifest_1794.log` and `metadata/cache_blob_1794.tmp` have no documentation here. Inspect them before relying on this repository for anything.
- **Promotional content omitted.** The upstream README contains a promotional "free key" banner that links to the Releases page. This README does not reproduce it, and no key is required by the documented steps here.
- **Single-player only.** Do not use cheats in online or multiplayer sessions.

## Development

The tracked files do not include build or test tooling, and the upstream README documents no development commands. To work on the documentation locally:

```bash
git clone https://github.com/joanvisions/sovereign-toolkit.git
cd sovereign-toolkit
```

Edit `README.md` and review it in any Markdown previewer before committing.

## Contributing

Contributions to the documentation are welcome. To propose a change:

```bash
git checkout -b docs/your-change
git add README.md
git commit -m "docs: describe your change"
git push origin docs/your-change
```

Then open a pull request on GitHub against the default branch. Keep claims limited to what the repository or upstream project documents.

## Support

- Open an issue on [this repository's issue tracker](https://github.com/joanvisions/sovereign-toolkit/issues) for problems with this mirror.
- For the original project, the upstream README points users to an issue tracker or discussion board on the upstream repository, [CruelMarshal/Europa-Universalis-5-Trainer](https://github.com/CruelMarshal/Europa-Universalis-5-Trainer).

## License

No `LICENSE` file is included in the tracked files of this repository, so no license terms are granted here. The upstream README names a license, but the license file itself is not present in this mirror. Check the upstream project for its current license terms before reusing or redistributing any code or binaries.

## Provenance and credits

- The original project is [CruelMarshal/Europa-Universalis-5-Trainer](https://github.com/CruelMarshal/Europa-Universalis-5-Trainer). All feature descriptions in this README come from its upstream README.
- This repository, `joanvisions/sovereign-toolkit`, mirrors that project. Its git history has been re-authored under this owner, so commits here do not reflect the upstream authors' commit history.
- Credit for the original trainer belongs to its upstream author(s) at CruelMarshal.
- The upstream repository's topics reference a number of *Europa Universalis* titles, including EU IV and EU II. Only the EU V trainer is described in this README.
