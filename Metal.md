# Metal

Metal is the GPU path on Apple Silicon. It is part of the `darwin-arm64` build. macOS has no Vulkan in this project. For Vulkan on the other platforms see [GPU-Acceleration](GPU-Acceleration).

## What runs on Metal

| Filter | On Metal | Notes |
|---|---|---|
| `whisper` | Yes | The backend name in the metadata is `mtl`. |
| `lyricsalign` | Allowed with `use_gpu=1` | Off by default. |
| `stemsplit`, Spleeter | No | The Spleeter graph runs on the CPU. See below. |
| `stemsplit`, RoFormer | Not enabled for `auto` | `auto` is the CPU on macOS. An explicit `use_gpu=1` on Metal is not verified on hardware. |

## Spleeter does not run on Metal

`stemsplit` opens the Metal device and then asks it about every operation of the graph. ggml-metal in the pinned whisper.cpp refuses `PAD` with padding before the data. The Spleeter graph needs that padding. The filter logs a line that says the device cannot run `PAD`, and uses the CPU backend instead.

The result is correct. It is the CPU's output. No Metal speed-up comes from it.

The log is easy to misread. The first line, `stemsplit: ggml backend 'mtl' (...)`, names the device that opened. It is printed before the graph check. Read the frame metadata for what ran:

```bash
ffmpeg -i in.mp3 -af "stemsplit=model=spleeter-2stems-f16.gguf:stem=vocals:use_gpu=1,ametadata=mode=print" -f null -
```

`lavfi.stemsplit.backend=cpu` means the CPU computed it. `mtl` would mean Metal did.

A speed or bit-identity comparison of Spleeter with `use_gpu=1` against `use_gpu=0` on a Mac compares the CPU with the CPU. It says nothing about Metal.

## The backend name is `mtl`

ggml's registry calls the backend `MTL`. This project lower-cases whatever the registry reports. On `darwin-arm64` the log and the metadata read:

```
whisper: ggml backend 'mtl' (Apple M4 Pro).
```

A program that reads this value, for example a media server, must match `mtl` and not `metal`.

## Nothing to install

The Metal shader source is embedded in the executable. It is source text, not a compiled `.metallib`. The user's machine compiles it the first time it is needed.

| Item | Fact |
|---|---|
| Install | Nothing. Nothing extra ships. |
| First use | ggml builds the Metal device and compiles the embedded shader source when it first builds its backend registry. The project measured 6.262 s for that on an M4. Later calls in the same process do not pay it again. |
| `use_gpu=0` | Does not start Metal. A CPU-only run does not pay the compile cost. |
| Frameworks | `Foundation`, `Metal`, `MetalKit` |

The build is made with osxcross. One ggml source line for macOS 15 residency sets is switched off for that toolchain. The build refuses to continue if that line is not found exactly once.

## Verified on hardware

The project ran the build on an M4 under macOS 26.5.2. The shaders compile on the real device. The `whisper` backend reports `mtl`, interactively and under launchd. This was measured on an earlier release. Other Apple Silicon chips are not verified on hardware.

## darwin-x86_64 has no Metal

Two reasons, either one is enough.

- ggml's Metal backend calls macOS APIs that exist only from macOS 10.15, without a guard. The `darwin-x86_64` build targets macOS 10.13. An older Intel Mac would crash instead of falling back.
- ggml's fast paths depend on the `Apple7` and `Metal3` GPU feature sets. No Intel or AMD GPU reports them. Those Macs would take ggml's slow generic paths, which is worse than doing nothing.

So the split follows the architecture. Apple Silicon gets the Metal path. Intel Macs stay on the CPU.

## CPU on the Mac

Neither Mac build chooses a CPU level at run time. See [CPU-Instruction-Sets](CPU-Instruction-Sets).

## Hardware video on macOS

VideoToolbox is built in on both Mac builds. See [Codecs-and-Libraries](Codecs-and-Libraries#hardware-acceleration-per-platform).

## Related pages

- [GPU-Acceleration](GPU-Acceleration)
- [Filter-stemsplit](Filter-stemsplit)
- [Filter-stemsplit-Spleeter](Filter-stemsplit-Spleeter)
- [Whisper-Word-Timestamps](Whisper-Word-Timestamps)
