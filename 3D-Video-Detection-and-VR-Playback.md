Kine supports 3D playback through its VR Video Player on Quest devices. Detection and playback are two separate things:

- **Auto-detection** decides whether Kine should route a video to the VR player automatically.
- **Play in VR** forces the video to open through the configured VR player, even if Kine did not detect it as 3D.

## Supported 3D Formats

| Format | Internal mode | Supported in VR | Detection |
|---|---:|---:|---|
| Side-by-side, SBS / HSBS | `left_right` | Yes | Filename, stream metadata, ExoPlayer metadata |
| Top-and-bottom, TAB / HTAB / OU | `top_bottom` | Yes | Filename, stream metadata, ExoPlayer metadata |
| Frame-sequential 3D MKV / FS3D | `block_lr`, `block_rl` | Yes | Filename `fs3d`, Matroska/FFmpeg metadata |
| Blu-ray 3D / MVC ISO | `mvc` | Yes | Stream metadata, Blu-ray metadata, filename hints |
| MVC MKV | `mvc` | Yes | Stream metadata, codec/profile metadata, filename hints |
| Flat stereoscopic MV-HEVC (spatial video) | `mvhevc_lr`, `mvhevc_rl` | Yes, with a compatible headset decoder | Stream metadata or filename hint |
| Normal 2D video | empty / `2d` | Yes, as a flat VR screen | Not treated as 3D |
| 2D ISO | empty / `2d` | Not currently supported in VR | Opens with an unsupported-feature message |

## Auto-Detection

Auto-detection is used when the user simply selects a video normally. Kine routes to the VR player only when it has enough information before playback starts.

Kine checks, in order:

1. **Stored stream details**

   If the video has already been scanned or played before, Kine checks the stored `stereo_mode`.

2. **Filename hints**

   If no stored mode exists, Kine checks the decoded filename/path.

3. **Playback-time metadata**

   If the file is played in 2D and Kine discovers 3D metadata during playback, the current playback usually remains in 2D. Kine can store the metadata so the next play can route correctly.

## Filename Detection

Filename detection is intentionally conservative.

### SBS

Detected as SBS when the filename contains a general `3D` marker and one of:

```text
sbs
hsbs
sidebyside
side-by-side
side by side
```

Examples:

```text
Movie.3D.SBS.mkv
Movie.3D.HSBS.mkv
Movie.3D.SideBySide.mkv
Movie.3D.Side-By-Side.mkv
```

A filename containing only `SBS` without a `3D` marker may not auto-route unless stream metadata exists.

### TAB / OU

Detected as top-and-bottom when the filename contains a general `3D` marker and one of:

```text
tab
htab
ou
hou
topandbottom
top-and-bottom
top and bottom
```

Examples:

```text
Movie.3D.TAB.mkv
Movie.3D.HTAB.mkv
Movie.3D.OU.mkv
Movie.3D.TopAndBottom.mkv
```

### FS3D

Detected directly from:

```text
fs3d
3d.fs
```

Examples:

```text
Movie.FS3D.mkv
Movie.3D.FS.mkv
```

This maps to `block_lr`, meaning left-eye frame first. Right-eye-first FS3D requires metadata such as `block_rl`.

### MVC / Blu-ray 3D

Detected as MVC if the decoded path contains one of these patterns:

```text
bd3d
3d + mvc
bd25 + 3d
bd50 + 3d
bd66 + 3d
bd100 + 3d
```

Examples:

```text
Movie.BD3D.iso
Movie.BD50-3D.iso
Movie.3D.MVC.mkv
```

### Flat MV-HEVC

Use both `3D` and `MV-HEVC` as separate tokens in the filename, for example `Movie.3D.MV-HEVC.mp4`. This hint assumes left-eye-first (`mvhevc_lr`). For right-eye-first (`mvhevc_rl`), Kine relies on metadata rather than the filename.

## Metadata Detection

Kine also reads stereoscopic metadata from media containers when available.

Supported metadata sources include:

- Matroska `stereo_mode`
- FFmpeg `AVStereo3D` side data
- ASF/WMV stereoscopic metadata
- H.264 MVC / Stereo High profile detection
- Blu-ray 3D stream hints and MVC metadata
- MV-HEVC multiview and eye-order metadata

Common stored modes include:

```text
left_right
right_left
top_bottom
bottom_top
block_lr
block_rl
mvc
mvhevc_lr
mvhevc_rl
```

For MVC, Kine deliberately stores `mvc` instead of pretending the video is SBS/TAB. This lets the Quest route the file to VR without enabling Kodi’s normal 2D stereoscopic split UI.

## Auto-Routing to VR

Auto-routing happens only when Kine is about to play an item and detects a non-2D stereo mode.

For normal files:

```text
stored stream details -> filename detection -> route to KineVRPlayer
```

For Blu-ray/ISO files, routing is more constrained. Kine only routes a disc image to VR when the selected Blu-ray action is effectively “play main title”. Expanded Blu-ray structure items such as `BDMV/index.bdmv` or playlist entries are kept on the 2D Blu-ray path.

If Kine detects 3D only after 2D playback has already started, it does not relaunch the VR player mid-playback. On Quest, it shows a warning that a 3D video is playing in 2D.

## Play in VR

`Play in VR` is different from auto-detection.

It forces the item through the configured VR player, even if Kine does not know whether the video is 3D. It still uses Kodi’s normal play path, so resume handling and plugin resolution work as much like normal playback as possible.

Important behavior:

- If Kine already knows the stereo mode, it passes it to the VR player.
- If Kine does not know the stereo mode, the video is launched as 2D.
- For SBS/TAB files, the built-in VR player may still detect container metadata through ExoPlayer after playback starts and switch to 3D layout (Kine v21.3.113+).
- For FS3D and MVC, the correct mode generally needs to be known at launch because they use different decode/render paths.
- `Play in VR` is not the same as “force this 2D-looking file to SBS”. It forces the VR player route, not an arbitrary stereo layout.

## Built-In VR Player Behavior

The built-in VR player handles modes as follows:

| Mode passed to VR | Behavior |
|---|---|
| `left_right` | SBS rendering |
| `top_bottom` | TAB rendering |
| `block_lr` / `block_rl` | FS3D decoded-frame compositor |
| `mvc` | MVC / Blu-ray 3D native pipeline |
| `mvhevc_lr` / `mvhevc_rl` | Displays the two decoded views on a flat virtual screen in the indicated eye order. Flat SDR MV-HEVC and Dolby Vision Profile 20 spatial video have been tested on Quest 3. A decoder that outputs only the primary view cannot produce stereo. |
| empty / `2d` / `mono` | Flat 2D screen in VR |

For ISO paths, the built-in VR player attempts the MVC/Blu-ray pipeline. If the ISO is not a 3D Blu-ray, it returns:

```text
2D ISO playback is not currently supported in VR.
```

## Practical Naming Recommendations

For reliable auto-detection, include explicit 3D markers in filenames:

```text
Movie.3D.SBS.mkv
Movie.3D.HSBS.mkv
Movie.3D.TAB.mkv
Movie.3D.HTAB.mkv
Movie.3D.FS.mkv
Movie.FS3D.mkv
Movie.BD3D.iso
Movie.BD50-3D.iso
Movie.3D.MVC.mkv
Movie.3D.MV-HEVC.mp4
```

If a file has correct container metadata, naming may not matter after it has been scanned or played once. If it has no metadata, filename hints are the safest way to make auto-routing reliable.
