<p align="center">
  <img src="qa/previews/waving.gif" width="96" height="104" alt="Clippy Pet waving">
  <img src="qa/previews/idle.gif" width="96" height="104" alt="Clippy Pet idle">
  <img src="qa/previews/running.gif" width="96" height="104" alt="Clippy Pet running">
  <img src="qa/previews/jumping.gif" width="96" height="104" alt="Clippy Pet jumping">
  <img src="qa/previews/failed.gif" width="96" height="104" alt="Clippy Pet failed">
</p>

<h1 align="center">Clippy Pet 📎</h1>

<p align="center"><strong>It looks like you're writing code. Would you like a paperclip to watch?</strong></p>

Codex can work for minutes at a time, and you want to know when it needs you. Clippy Pet shows you.
It runs while Codex works, waits when Codex is blocked on you, and winces when a run fails.

Clippy Pet is an **unofficial** animated paperclip pet for the ChatGPT desktop app and the Codex CLI.
It is free, open source and made of two files: a small JSON file and an image.

## Install it with one command

Use this on macOS, Linux or another Unix system. It needs `curl`, `tar` and either `sha256sum` or
`shasum`.

```sh
curl -fsSL https://the-vibey-project.github.io/clippy-pet/install.sh | sh
```

If it stops with `could not resolve a release tag`, the site is still serving an older script. Name
the release yourself:

```sh
curl -fsSL https://the-vibey-project.github.io/clippy-pet/install.sh \
  | CLIPPY_PET_VERSION=v1.1.0 sh
```

Then pick the pet:

- **ChatGPT desktop app:** open **Settings → Pets → Clippy Pet**. If it is not listed, restart the app.
- **Codex CLI:** type `/pets clippy-pet`. Your terminal must be able to
  [draw images](docs/get-started/select.md).

The script downloads one 1.6 MB archive and checks its SHA-256 checksum. Then it copies the two files
into `~/.codex/pets/clippy-pet/`. It needs no `sudo`, starts no background process and sends nothing
home. You can [read the script](scripts/install.sh) first, or
[what it does step by step](docs/packages/curl.md).

[![Release](https://img.shields.io/github/v/release/the-vibey-project/clippy-pet?include_prereleases&sort=semver)](https://github.com/the-vibey-project/clippy-pet/releases/latest)
[![Validate](https://github.com/the-vibey-project/clippy-pet/actions/workflows/validate.yml/badge.svg)](https://github.com/the-vibey-project/clippy-pet/actions/workflows/validate.yml)
[![Packaging CI](https://github.com/the-vibey-project/clippy-pet/actions/workflows/packaging-ci.yml/badge.svg)](https://github.com/the-vibey-project/clippy-pet/actions/workflows/packaging-ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## What each animation means

There are nine animations, and each one loops cleanly. The app decides when to play them.

| Animation | When you see it |
|:-:|---|
| <img src="qa/previews/idle.gif" width="72" alt="Clippy Pet breathing"><br>idle | Nothing is running |
| <img src="qa/previews/running-right.gif" width="72" alt="Clippy Pet running right"><br>running-right | Codex is working |
| <img src="qa/previews/running-left.gif" width="72" alt="Clippy Pet running left"><br>running-left | Codex is working |
| <img src="qa/previews/running.gif" width="72" alt="Clippy Pet running toward you"><br>running | Codex is working |
| <img src="qa/previews/review.gif" width="72" alt="Clippy Pet reading"><br>review | Codex is reading a diff |
| <img src="qa/previews/waiting.gif" width="72" alt="Clippy Pet waiting"><br>waiting | Codex needs you |
| <img src="qa/previews/failed.gif" width="72" alt="Clippy Pet wincing"><br>failed | A run hit an error |
| <img src="qa/previews/jumping.gif" width="72" alt="Clippy Pet jumping"><br>jumping | Something went well |
| <img src="qa/previews/waving.gif" width="72" alt="Clippy Pet waving"><br>waving | Hello or goodbye |

The eyes also follow your pointer. They have [sixteen look directions](qa/look-directions.png), one
every 22.5°.

<details>
<summary><strong>See every frame on one sheet</strong></summary>

![Clippy Pet animation contact sheet](qa/contact-sheet.png)

The rows are idle, running-right, running-left, waving, jumping, failed, waiting, running and review.
The last two rows are the look directions: 000 to 157.5°, then 180 to 337.5°. The image is a WebP of
1536×2288 pixels, with 8 columns and 11 rows of 192×208 cells.
</details>

## Other ways to install

The macOS, Linux and web files are attached to the
[latest release](https://github.com/the-vibey-project/clippy-pet/releases/latest). In the names below,
replace `<version>` with the release number, such as `1.1.0`.

### macOS: a disk image

1. Download `Clippy-Pet-<version>.dmg` and open it.
2. For your user only, open **Install Clippy Pet.app**. It needs no administrator password.
3. For a system-wide install, open **Clippy-Pet-\<version\>.pkg** instead. Other users then run
   `clippy-pet install` once each.

macOS will warn you, because Apple has not notarized these builds yet. Right-click the file and choose
**Open**, or allow it under **System Settings → Privacy & Security**. The one-command install avoids
the warning. The [macOS page](docs/packages/macos.md) has the details, including a terminal command
for the `.pkg`.

### Linux: a native package

Debian and Ubuntu:

```sh
sudo apt install ./clippy-pet_<version>_all.deb
```

Fedora and RHEL (on openSUSE, use `zypper` in place of `dnf`):

```sh
sudo dnf install ./clippy-pet-<version>-1.noarch.rpm
```

Alpine:

```sh
sudo apk add --allow-untrusted \
  ./clippy-pet_<version>_noarch.apk
```

Arch:

```sh
sudo pacman -U ./clippy-pet-<version>-1-any.pkg.tar.zst
```

Then copy the pet into your own `~/.codex`, because a package cannot write to your home folder:

```sh
clippy-pet install
```

These packages also add a login entry. It runs `clippy-pet sync`, which puts the pet back if it is
missing and never overwrites it. The [Linux page](docs/packages/linux.md#about-the-autostart-entry)
shows how to turn it off.

### From a copy of the repository

```sh
git clone https://github.com/the-vibey-project/clippy-pet
./clippy-pet/scripts/install.sh
```

### By hand, including on Windows

There is no Windows installer. On any system, you can copy `pet.json` and `spritesheet.webp` into
`${CODEX_HOME:-$HOME/.codex}/pets/clippy-pet/`. Every installer ends with that same copy.

### ChatGPT on the web

The web version takes an older image layout, called v1.

1. Download `spritesheet-v1.webp` from the latest release, or build it with `make v1`.
2. Upload it under **Settings → Personalization → Pet**.

You get all nine animations. The eyes do not follow your pointer, because v1 has no look directions.

### Not available yet

Homebrew, MacPorts, Flatpak, Snap, AUR, COPR and an apt repository are planned. AppImage and Nix are
built or checked in CI, but no release includes them yet. The
[package manager list](docs/packages/managers.md) gives the status of each one.

## Remove it

After the one-command install or a copy by hand, delete the folder:

```sh
rm -rf "${CODEX_HOME:-$HOME/.codex}/pets/clippy-pet"
```

If you used a Linux package or the macOS `.pkg`, run `clippy-pet uninstall`. Then
[remove the package too](docs/get-started/uninstall.md). On Linux, the login entry would otherwise put
the pet back.

## Check what you downloaded

- **Checksums are signed.** The release workflow signs each `SHA256SUMS` file with cosign, a signing
  tool. No long-lived key is involved.
- **Builds are traceable.** Every file in that list has an attestation, a signed record of the
  workflow that built it.
- **Archives are reproducible.** Building the same tag again gives the same bytes.
- **The macOS installers are not covered yet.** The `.dmg` and `.pkg` are missing from the checksums
  and attestations.

[Verify downloads](docs/packages/verify.md) has the commands.
[Shipping two files like they matter](docs/blog/posts/2026-09-30-shipping-two-files-like-they-matter.md)
explains each step of the release, so you can copy it.

## How the art was tested, and where it falls short

A validator checks the files on every pull request. The look directions were also tested blind, with
the labels hidden:

- **Blind test:** 11 of 14 pairs passed.
- **Labelled review:** 13 of 16 frames passed, and 3 got a warning.

Four frames were then retouched. In a separate blind recheck, correct answers on those four rose from
10 of 16 to 13 of 16. The first two tests have not been repeated on the new art.

Two problems remain at small sizes. At 64 pixels, most of the upward looks read as level. On dark
terminals, the eyebrows disappear.

The [QA page](docs/how-it-works/qa.md) explains every number, and the raw reports are in [`qa/`](qa/).

## Make your own pet

You can reuse all of this under the MIT license: the [frames](source/frames/), the image layout, the
validator and the installers. [Make your own pet](docs/make/index.md) shows how to recolor Clippy Pet
or start from nothing. Then post yours in
[Show and tell](https://github.com/the-vibey-project/clippy-pet/discussions/categories/show-and-tell).

To check your files, run the validator from the repository:

```sh
python3 -m venv .venv && . .venv/bin/activate
python3 -m pip install -r requirements-dev.txt
make validate
```

The QA page lists [everything it checks](docs/how-it-works/qa.md#the-validator).

## Get help or contribute

- **Something is broken:** see [troubleshooting](docs/get-started/troubleshooting.md), then
  [open an issue](https://github.com/the-vibey-project/clippy-pet/issues/new/choose).
- **You have a question:** ask in
  [Discussions](https://github.com/the-vibey-project/clippy-pet/discussions).
- **You found a security problem:** report it privately, as [SECURITY.md](SECURITY.md) describes.
- **You want to change something:** [CONTRIBUTING.md](CONTRIBUTING.md) covers setup, branches and pull
  requests. [Build it with us](docs/index.md#build-it-with-us) lists open problems. The
  [code of conduct](CODE_OF_CONDUCT.md) applies everywhere.

The [documentation site](https://the-vibey-project.github.io/clippy-pet/) is published from `main`, so
it can be older than the pages in this repository.

## Who makes it

[Adam Matthew Steinberger](docs/project/author.md) maintains Clippy Pet. He is a staff software
engineer in Greenville, SC, and he also takes a few fixed-scope contracts. That page lists them, along
with who he works with and how to reach him.

He also makes [vibey](https://github.com/the-vibey-project/vibey), a free and open-source AI principal
software engineer: a copilot for your Claude Code or Codex session.

## License and trademarks

Copyright © 2026 [Adam Matthew Steinberger](https://vibewithadam.matthewsteinberger.com). Original
project contributions are under the [MIT license](LICENSE). [AUTHORS.md](AUTHORS.md) lists the authors.

**Clippy Pet is not affiliated with or endorsed by Microsoft or OpenAI.** It is a third-party pet that
follows OpenAI's documented pet file format, and the paperclip artwork is original.

"Clippy", "Clippit", "Office" and "Microsoft" may be trademarks of Microsoft Corporation. The MIT
license grants no rights to them. Read [NOTICE.md](NOTICE.md) before you redistribute Clippy Pet or use
it commercially.

---

Built by [Adam Matthew Steinberger](https://vibewithadam.matthewsteinberger.com) · [more open source](https://vibewithadam.matthewsteinberger.com/open-source)
