# Auto-create directories

This is a small patch to FFmpeg's I/O layer. When a muxer opens a **local file for writing**, the missing parent directories are created first. You no longer need `mkdir -p` before such an output.

**Since:** v1.0.33.

**Read the next section before you rely on it.** It does not cover every output.

## What is covered

The patch hooks `io_open_default` in `libavformat/options.c`. That is the function a muxer calls when it opens **additional files through its format context**. Checked on v1.0.47 (linux-x86_64):

| Output | Missing directory created? |
|---|---|
| An image sequence, `ffmpeg -i in.mp4 -frames:v 2 img/x/f_%02d.png` | **Yes.** `img/x/` appears. |
| HLS segments, `-hls_segment_filename h/seg/s_%03d.ts` | **Yes.** `h/seg/` appears. |
| The HLS playlist, `h/pl/index.m3u8` | **Yes.** `h/pl/` appears. |
| A single-file output opened by the `ffmpeg` tool itself, for example `d1/d2/o.mp4`, `sp/out.webp` (spritevtt) or `a/b/ch.vtt` (chapters_vtt) | **No.** FFmpeg stops with `No such file or directory`. |

So the rule is:

- Files that a muxer opens itself (image sequences, HLS and similar playlists and segments) get their directories created.
- The first output file of a normal `ffmpeg -i in out.ext` is opened by the ffmpeg tool. It is not covered. Create its directory first.

The companion file of a muxer, such as the `.vtt` next to a sprite sheet, goes into the directory of the main output. That directory must exist.

Other muxers that open files through the format context use the same path. Only image2 and HLS were run for this page.

## Quick example

```bash
# Works: image2 opens each frame file itself
ffmpeg -i input.mp4 -frames:v 2 frames/2026/f_%02d.png

# Does not work: the output file is opened by the tool
mkdir -p out/2026
ffmpeg -i input.mp4 -c copy out/2026/movie.mp4
```

## Rules

| Rule | Detail |
|---|---|
| Write only | Input paths are never touched. |
| Local paths only | A URL with `://` (for example `rtmp://...`) is skipped. |
| Both separators | `/` and `\` are understood. |
| Windows | Drive letters (`C:\`) and UNC prefixes (`\\server\share`) are skipped, not created. |
| Mode | New directories get mode `0755` on Unix. |
| No directory part | A bare file name in the current directory does nothing. |
| Failure | Best effort. If a directory cannot be made (permissions), the original open error is what you see. |

## Platform notes

The patch is in every platform build. It uses `mkdir` on Unix and `_mkdir` on Windows.

Do not expect `ffmpeg -i in.mp4 out/dir/file.mp4` to create `out/dir` on v1.0.47. The only test the project runs for this feature writes an image file.
