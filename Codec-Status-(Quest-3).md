## Available Hardware Decoders

| Decoder | Type | MIME Types |
|:--------|:-----|:-----------|
| `c2.qti.avc.decoder` | Qualcomm HW | video/avc (H.264) |
| `c2.qti.hevc.decoder` | Qualcomm HW | video/hevc (H.265) |
| `c2.qti.vp9.decoder` | Qualcomm HW | video/x-vnd.on2.vp9 |
| `c2.qti.av1.decoder` | Qualcomm HW | video/av01 |
| `c2.dolby.decoder.hevc` | Dolby HW | video/dolby-vision |
| `c2.dolby.eac3.decoder` | Dolby HW | audio/ac3, audio/eac3, audio/eac3-joc |

Low-latency variants also available: `c2.qti.avc.decoder.low_latency`, `c2.qti.hevc.decoder.low_latency`, `c2.qti.vp9.decoder.low_latency`, `c2.qti.av1.decoder.low_latency`.

## Dolby Vision Decoder Capabilities

Queried from `c2.dolby.decoder.hevc` at startup:

| Profile | Name | ID |
|:--------|:-----|:---|
| Profile 5 | DvheStn (single-layer, no HDR10 fallback) | 32 |
| Profile 8 | DvheSt (single-layer, HDR10 fallback) | 256 |

Profile 7 (DvheDtb, dual-layer with HDR10 fallback) is **not advertised** but accepted by the decoder — all Profile 7 test files played successfully via `c2.dolby.decoder.hevc`.

## Confirmed Working (All HW, Zero Software Fallbacks)

| Content | Resolution | Video Decoder | Audio Decoder |
|:--------|:----------|:-------------|:--------------|
| HEVC Main 10 HDR10 (PQ/BT.2020) | 3580x2156, 3840x1600 | `c2.qti.hevc.decoder` | `c2.dolby.eac3.decoder` |
| HEVC Main 10 SDR (BT.709) | 3840x1606 | `c2.qti.hevc.decoder` | `c2.dolby.eac3.decoder` |
| HEVC Main SDR | 3840x1600 | `c2.qti.hevc.decoder` | `c2.dolby.eac3.decoder` |
| Dolby Vision Profile 5 HEVC | 3840x1920 | `c2.dolby.decoder.hevc` | `c2.dolby.eac3.decoder` |
| Dolby Vision Profile 7 FEL HEVC | 3840x2160 | `c2.dolby.decoder.hevc` | various |
| Dolby Vision Profile 8 HEVC | 3840x2160, 3840x2014 | `c2.dolby.decoder.hevc` | various |
| Dolby Vision Profile 8 HLG HEVC | 3840x2160 @ 60fps | `c2.dolby.decoder.hevc` | — |
| AV1 Main HDR10 (PQ/BT.2020) | 3840x1612 | `c2.qti.av1.decoder` | — |
| VP9 Profile 2 HDR10 (PQ/BT.2020) | 3840x1620, 3840x2160 | `c2.qti.vp9.decoder` | — |
| H.264 High 1080p | 1920x1080 | `c2.qti.avc.decoder` | `c2.dolby.eac3.decoder` |
| H.264 High 4K | 3840x2160 | `c2.qti.avc.decoder` | `c2.dolby.eac3.decoder` |

## Renderer

All video uses `CRendererMediaCodecSurface` (zero-copy direct surface rendering). Video goes to XBMCVideoView (SurfaceView with `setZOrderMediaOverlay`), GUI/OSD renders on XBMCMainView (SurfaceView with `setZOrderOnTop`) — layered compositing via Android's SurfaceFlinger.

## MediaCodec Output Format Details

MediaCodec reports output format in two phases:

1. **Configure phase** — format reported at codec configuration time (mime = original codec type, color-format = 0)
2. **Decode phase** — format reported after first frame decoded (mime = `video/raw`, color-format = 0x7F000789 `COLOR_FormatSurface`)

A third identical format change event often follows shortly after the decode phase.

### c2.qti.hevc.decoder (Qualcomm HEVC)

**HDR10 content — preserves HDR metadata through decode:**

| Content | Configure Phase | Decode Phase | Metadata |
|:--------|:---------------|:-------------|:---------|
| The Moment (3580x2156) | BT.2020 / ST2084 (PQ), Limited | BT.2020 / ST2084 (PQ), Limited | hdr-static-info (25B) |
| A Private Life (3840x1600) | BT.2020 / ST2084 (PQ), Limited | BT.2020 / ST2084 (PQ), Limited | hdr-static-info (25B) |

**HEVC with no color metadata in stream:**

| Content | Configure Phase | Decode Phase | Metadata |
|:--------|:---------------|:-------------|:---------|
| HEVC Main 10 (3840x2160, 60fps) | Limited, N/A std/xfer | BT.2020 / SDR, Limited | hdr-static-info (25B) |

**SDR content:**

| Content | Configure Phase | Decode Phase | Metadata |
|:--------|:---------------|:-------------|:---------|
| Whistle (3840x1600) | BT.709 / SDR, Limited | BT.709 / SDR, Limited | hdr-static-info (25B, empty/default) |
| Monarch S02E01 (3840x1606) | BT.709 / SDR, Limited | BT.709 / SDR, Limited | hdr-static-info (25B, empty/default) |

**Notes:**

- SDR content includes a 25-byte `hdr-static-info` field — this is a default/empty structure from the Qualcomm decoder, not actual HDR metadata.
- Height alignment: decoder rounds up to 16-pixel multiples (1606→1608), uses `crop-bottom` to report actual content area.
- Width alignment: 3580→3584, uses `crop-right=3579`.
- HEVC content with no color tags in the stream (`yuv420p10le(tv)` without bt2020/smpte2084) gets assigned BT.2020 standard but SDR transfer by the decoder in the decode phase.

### c2.qti.av1.decoder (Qualcomm AV1)

**HDR10 content — preserves HDR metadata through decode:**

| Content | Configure Phase | Decode Phase | Metadata |
|:--------|:---------------|:-------------|:---------|
| AV1 4K HDR Jolt clip (3840x1612, 24fps) | BT.2020 / ST2084 (PQ), Limited | BT.2020 / ST2084 (PQ), Limited | hdr-static-info (25B) |

**Notes:**

- AV1 HDR10 preserves BT.2020/PQ through decode, same as HEVC.
- Decoder reports lower max dimensions than HEVC: `max-width=7680, max-height=4050` (vs 8192x4320).
- Configure phase includes `hdr-static-info` (unlike HEVC which only has it in decode phase).

### c2.qti.vp9.decoder (Qualcomm VP9)

**HDR10 content — preserves HDR metadata through decode:**

| Content | Configure Phase | Decode Phase | Metadata |
|:--------|:---------------|:-------------|:---------|
| VP9 Profile 2 HDR (3840x1620, 24fps) | BT.2020 / ST2084 (PQ), Limited | BT.2020 / ST2084 (PQ), Limited | hdr-static-info (25B) |
| VP9 Profile 2 HDR (3840x2160, 60fps) | BT.2020 / ST2084 (PQ), Limited | BT.2020 / ST2084 (PQ), Limited | hdr-static-info (25B) |

**Notes:**

- VP9 HDR10 preserves BT.2020/PQ through decode, same as HEVC and AV1.
- Same lower max dimensions as AV1: `max-width=7680, max-height=4050`.
- Configure phase includes `hdr-static-info` (same as AV1, unlike HEVC).

### c2.qti.avc.decoder (Qualcomm AVC/H.264)

| Content | Configure Phase | Decode Phase |
|:--------|:---------------|:-------------|
| Dinosaurs S01E01 (1920x1080) | N/A (no color keys) | BT.709 / SDR, Limited |

**Notes:**

- Configure phase omits all color metadata keys (range, standard, transfer).
- Height alignment: 1080→1088, with `crop-bottom=1079`.

### c2.dolby.decoder.hevc (Dolby Vision)

**All DV content — decoder always tone-maps to BT.709/SDR:**

| Content | Profile | Configure Phase | Decode Phase | Metadata |
|:--------|:--------|:---------------|:-------------|:---------|
| DV FEL Woman at 80s | P7 (compat 6) | BT.2020 / PQ, Limited | **BT.709 / SDR**, Limited | cta861 cll=0, fall=0 |
| DV FEL Power Rangers | P7 (compat 6) | BT.2020 / PQ, Limited | **BT.709 / SDR**, Limited | cta861 cll=0, fall=0 |
| DV FEL P7 CMV4.0 4000nits | P7 (compat 6) | BT.2020 / PQ, Limited | **BT.709 / SDR**, Limited | cta861 cll=0, fall=0 |
| Knight of Seven Kingdoms | P5 | **Full range**, N/A std/xfer | **BT.709 / SDR**, Limited | cta861 cll=0, fall=0 |
| DV P8 HLG (3840x2160, 60fps) | P8 (compat 4) | BT.2020 / **HLG**, Limited | **BT.709 / SDR**, Limited | cta861 cll=0, fall=0 |
| 48 Hrs FEL BL Comparison | P8 (compat 1) | BT.2020 / PQ, Limited | **BT.709 / SDR**, Limited | cta861 cll=0, fall=0 |
| DV dvhe (3840x2014) | P8 (compat 1) | BT.2020 / PQ, Limited | **BT.709 / SDR**, Limited | cta861 cll=0, fall=0 |

**Notes:**

- The Dolby decoder **always** tone-maps to BT.709/SDR on Quest 3. It outputs to the display-owned SurfaceView surface via `CRendererMediaCodecSurface` (surface output is required for DV decoders). The reason for the tone-mapping is unclear — it may be a firmware-level decision by `c2.dolby.decoder.hevc`, or the decoder may require additional API signaling (e.g., HDR metadata on the output surface) that isn't currently being set.
- Configure phase correctly reports BT.2020/PQ (or HLG) for Profile 7 and 8 content but the decoded output always resets to BT.709/SDR.
- CTA-861.3 metadata (MaxCLL, MaxFALL) is zeroed in all decoded output — no HDR metadata passes through.
- Knight of Seven Kingdoms (streaming DV Profile 5) is the only file where the configure phase reports Full range with no color standard/transfer. Profile 5 (DvheStn) is single-layer with no HDR10 base layer, so the HEVC bitstream carries no explicit color metadata in its headers — the Dolby decoder interprets color from the DV RPU metadata instead. Profile 7 files have a valid HDR10 base layer with proper color volume metadata (BT.2020, PQ, Limited).
- DV FEL P7 CMV4.0 file had `SPS NALU missing or invalid` and `PPS NALU missing or invalid` warnings with empty csd-0 (Extradata-Size: 23), but played successfully.
- DV P8 HLG file (compat_id 4) triggered ffmpeg warning: `Multiple Dolby Vision RPUs found in one AU. Skipping previous.`
- Tested DV Profile 8 with compatibility IDs 1 (no HDR10 fallback) and 4 (HLG) — both tone-mapped to SDR, consistent with all other DV profiles.

**FEL (Full Enhancement Layer) passthrough — confirmed:**

Kodi's bitstream converter (`BitstreamConverter.cpp`) handles DV NAL units based on two flags:
- `m_removeDovi` — strips all DV NALs (UNSPEC62 RPU + UNSPEC63 EL) when DV is not in allowed HDR formats
- `m_convert_dovi` — converts RPU (Profile 7→8) and drops the enhancement layer

On Quest 3 with `convertDovi=false` (the default when the Dolby decoder handles Profile 7 natively), both flags are false. This means:
- **HEVC_NAL_UNSPEC62** (DV RPU metadata) → passes through untouched to decoder
- **HEVC_NAL_UNSPEC63** (DV Enhancement Layer / FEL) → passes through untouched to decoder

The Dolby decoder receives the **complete dual-layer stream** (BL + EL + RPU) for Profile 7 FEL content. The tone-mapping to BT.709/SDR is a deliberate firmware-level decision by `c2.dolby.decoder.hevc`, not a missing-data problem.

Note: if `convertDovi` were true (Profile 7→8 conversion mode), the enhancement layer would be dropped (`"Ignore the enhancement layer, may or may not help"`) and the RPU would be converted via libdovi. The non-conversion path is the one that preserves FEL.

### Common Output Format Fields

All decode-phase output formats include:

| Field | Value | Notes |
|:------|:------|:------|
| `color-format` | 2130708361 (0x7F000789) | `COLOR_FormatSurface` — surface-rendered, no CPU buffer access |
| `frame-rate` | 30 | Hardcoded decoder default, not actual video frame rate. Kodi uses demuxer fps. |
| `max-width` | 8192 (HEVC/AVC), 7680 (VP9/AV1) | Maximum supported decode width |
| `max-height` | 4320 (HEVC/AVC), 4050 (VP9/AV1) | Maximum supported decode height |
| `feature-secure-playback` | 0 | No DRM/secure decode path |
| `sar-width` / `sar-height` | 1 / 1 | Square pixels |
| `priority` | 0 | Default priority |
| `rotation-degrees` | 0 | No rotation |

## Audio

- Dolby Atmos (E-AC-3 JOC) correctly detected as 12-channel object-based audio, decoded to PCM
- No passthrough — Quest has no bitstream output (`AE_DEVTYPE_PCM`, fixed in quest.7)
- All audio decoded to `AE_FMT_S16NE` at 48000 Hz

## HDR / EGL Surface Status

- Display reports: Dolby Vision, HDR10, HLG
- `HDRConfig: 1` — FP16 (16-bit per channel, 64-bit per pixel) EGL config available
- `HDRExtensions: 0` — `EGL_EXT_gl_colorspace_bt2020_pq` extension missing
- `EGL_EXT_surface_SMPTE2086_metadata` — present
- `EGL_EXT_pixel_format_float` — present
- "Prefer HDR GUI surface" setting uses the FP16 config for GUI rendering, improving alpha blending and gradient quality
- The FP16 GUI surface does not affect video rendering — video goes through the separate VideoView surface via `CRendererMediaCodecSurface`

## Not Yet Tested

- VP9 SDR content
- AV1 SDR content
- DTS audio
- AAC / FLAC / Opus audio

