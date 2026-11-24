# Installation

You download one archive for your platform, check it, and unpack it. There is no installer.

## 1. Pick an archive

Releases are on the [releases page](https://github.com/NoMercy-Entertainment/nomercy-ffmpeg/releases). Each release has one archive per platform.

The name is `ffmpeg-9.1-<platform>-<release>.<ext>`. Example for release v1.0.50 on Linux x86_64: `ffmpeg-9.1-linux-x86_64-v1.0.50.tar.gz`.

| Platform | Name before the release tag | Extension |
|---|---|---|
| Linux x86_64 | `ffmpeg-9.1-linux-x86_64` | `.tar.gz` |
| Linux ARM64 | `ffmpeg-9.1-linux-aarch64` | `.tar.gz` |
| Windows x86_64 | `ffmpeg-9.1-windows-x86_64` | `.zip` |
| Windows ARM64 | `ffmpeg-9.1-windows-aarch64` | `.zip` |
| macOS Apple Silicon | `ffmpeg-9.1-darwin-arm64` | `.tar.gz` |
| macOS Intel | `ffmpeg-9.1-darwin-x86_64` | `.tar.gz` |
| FreeBSD x86_64 | `ffmpeg-9.1-freebsd-x86_64` | `.tar.gz` |

The `9.1` in the name is the FFmpeg release line. The binary inside says `9.1` when you run `ffmpeg -version`. A new FFmpeg point release, for example 9.1.1, keeps `9.1` in the name. The release tag at the end changes with every release.

Up to v1.0.49 the archives were named `ffmpeg-9.0-…`. A download that names the full file has to follow the new name. A download that picks the asset by its platform name keeps working, and so does the [npm package](npm-Package).

See [Platforms](Platforms) for what each system needs.

## 2. Check the archive

Every archive has a `.sha256` file next to it. The file holds only the hash.

```sh
echo "$(cat ffmpeg-9.1-linux-x86_64-v1.0.50.tar.gz.sha256)  ffmpeg-9.1-linux-x86_64-v1.0.50.tar.gz" | sha256sum -c
```

On macOS, use `shasum -a 256 -c` instead of `sha256sum -c`.

On Windows, compare the hash with PowerShell. It prints `True` when they match:

```powershell
(Get-FileHash ffmpeg-9.1-windows-x86_64-v1.0.50.zip -Algorithm SHA256).Hash -eq (Get-Content ffmpeg-9.1-windows-x86_64-v1.0.50.zip.sha256).Trim()
```

Every release also has a `manifest.json`. It lists all archives with their SHA-256 digest and size. It also names the release tag and the commit it was built from.

The manifest is not signed. Release v1.0.50 ships no signature file.

## 3. Unpack and run

The archive unpacks into the current folder, so unpack it into a folder of its own.

```sh
mkdir ffmpeg && tar -xzf ffmpeg-9.1-linux-x86_64-v1.0.50.tar.gz -C ffmpeg
cd ffmpeg
./ffmpeg -version
```

The archive holds `ffmpeg`, `ffprobe`, `ffplay`, the `espeak-ng-data` folder and two libbluray `.jar` files. Keep `espeak-ng-data` next to the binary. The `lyricsalign` filter looks for it there.

On Windows, unzip the archive and run `ffmpeg.exe`.

## macOS

The binaries on macOS are ad-hoc code-signed with `rcodesign` during packaging. Apple Silicon requires a valid signature, so this is mandatory there.

## NoMercy MediaServer

The MediaServer downloads these releases. How it updates itself and what it verifies is described by the MediaServer project. It is not verified here.

## From Node.js

Use the [npm-Package](npm-Package). It downloads the right archive for you.
