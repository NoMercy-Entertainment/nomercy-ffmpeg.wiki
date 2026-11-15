# NoMercy FFmpeg

NoMercy FFmpeg is a custom build of FFmpeg 9.0 (built from the 9.0.2 point release). It is made for the NoMercy MediaServer. You can use it on its own too.

It is **not** stock FFmpeg. It adds filters, muxers, input protocols and codecs that the official build does not have. It is built for seven platforms and ships as one self-contained archive per platform.

These pages describe the latest release, v1.0.47.

## Who this is for

| You want to | Start here |
|---|---|
| Download and run the binaries | [Installation](Installation) |
| Know which systems are supported | [Platforms](Platforms) |
| Use the binary from Node.js or a CI script | [npm-Package](npm-Package) |
| Check what protects a release | [Security](Security) |
| Read the licence | [License](License) |

## What you get

- `ffmpeg` and `ffprobe` on every platform. `ffplay` is included where it is built.
- Codec libraries built in. No separate `.so`, `.dll` or `.dylib` files to install.
- Hardware acceleration that is detected at run time. A machine without a GPU simply runs on the CPU.

## Where to go next

- New here: read [Installation](Installation), then [Platforms](Platforms).
- Using the binary from code: read [npm-Package](npm-Package).
- Wondering about trust: read [Security](Security).
- The source code is at [github.com/NoMercy-Entertainment/nomercy-ffmpeg](https://github.com/NoMercy-Entertainment/nomercy-ffmpeg).

## About NoMercy Entertainment

Website: [nomercy.tv](https://nomercy.tv). Contact: support@nomercy.tv.
