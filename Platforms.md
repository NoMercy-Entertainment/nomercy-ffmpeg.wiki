# Platforms

Seven platforms are built and released. Each has one archive. Codec libraries are inside the executables.

| Platform | Architecture | Runtime it uses |
|---|---|---|
| Linux | x86_64 | The system glibc, 2.35 or newer. Codec, C++ and OpenMP libraries are static. |
| Linux | aarch64 | Fully static. VAAPI, NVENC/CUDA and Vulkan are compiled in. Not verified on hardware. |
| Windows | x86_64 | Windows system DLLs |
| Windows | aarch64 (ARM64) | Windows system DLLs |
| macOS | x86_64 | Apple system libraries and frameworks |
| macOS | arm64 (Apple Silicon) | Apple system libraries and frameworks |
| FreeBSD | x86_64 | FreeBSD base system, linked dynamically. Codec libraries are static. |

Hardware acceleration is detected at run time. On a machine without a GPU the same binary runs on the CPU. See [Installation](Installation) for how to get an archive.

## Linux x86_64

There is one archive and nothing to select. It does CPU work and uses hardware acceleration on supported GPUs.

| | |
|---|---|
| Minimum | glibc 2.35 or newer |
| Systems | Ubuntu 22.04, Debian 12 and everything newer |
| For GPU work | The matching GPU driver and loader |

On an older system the loader refuses the binary before FFmpeg starts. The message is `version 'GLIBC_2.35' not found`.

Releases up to v1.0.45 were fully static and ran on any Linux. From v1.0.46 the glibc floor applies.

The floor is 2.35 because the build links against a glibc 2.35 sysroot taken from Ubuntu 22.04. Only glibc comes from that sysroot. The build refuses any import above `GLIBC_2.35` in the final executables.

The archive ships no `.so` files.

## Linux aarch64

One fully static build. It does not depend on the system glibc. No ARM GPU has been exercised. See [GPU-Acceleration](GPU-Acceleration#linux-and-freebsd-runtime).

## Windows ARM64

The native build is a performance improvement. Windows on ARM can also run the `windows-x86_64` build under its x64 emulation.

How it differs from `windows-x86_64`:

| Component | windows-x86_64 | windows-aarch64 | Why |
|---|---|---|---|
| NVENC, CUDA, AMF, QSV | yes | no | No NVIDIA, AMD or Intel GPU exists on Windows on ARM |
| SVT-AV1 dotprod and i8mm kernels | n/a | no | Optional extensions. Baseline NEON is on. Enabling them would raise the hardware floor for every device. |
| Everything else | yes | yes | x264, x265, AV1, VPx, opus, xavs2, zimg, Vulkan and all NoMercy filters and muxers |

This build is made with llvm-mingw (clang and lld), not GCC. The build pipeline cannot run an ARM64 Windows binary, so the build job only checks the PE header. Release candidates are checked on GitHub's hosted ARM64 Windows runner before a release.

## FreeBSD

The supported baseline is FreeBSD 14.3. The binary links the FreeBSD base system dynamically, so Vulkan drivers can load. Codec libraries stay static.

## macOS

Both builds are ad-hoc code-signed. See [Installation](Installation).

Both builds carry the Metal backend for the ggml filters. An Intel Mac uses it only with a discrete GPU that reports Metal 3. See [Metal](Metal).

## npm support

The [npm-Package](npm-Package) supports six of these platforms. FreeBSD is not one of them.
