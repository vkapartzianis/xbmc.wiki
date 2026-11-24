Kine's built-in VR player uses the subtitle settings you choose in the 2D interface before starting playback. Most appearance controls are under **Settings > Player > Subtitles**. Switch the settings level to **Expert** to see all available options. External VR players use their own subtitle settings.

## Position and depth in 3D movies

A 3D movie can have ordinary **2D subtitles** (the same image for both eyes) or **authored 3D subtitles** (separate eye images or depth information supplied by the movie). The following controls apply to **2D subtitles on a 3D movie**, including side-by-side, top-and-bottom, and frame-sequential video:

| Setting | What it does |
| --- | --- |
| **Stereoscopic 3D placement of subtitles: 2D position on screen** (default) | Places subtitles over the picture, as when playing a 2D video in VR. Text and PGS subtitles use the cue's vertical position when available. Otherwise, Kine uses the configured vertical alignment and margin. |
| **Stereoscopic 3D placement of subtitles: Under the screen** | Places subtitles in a strip below the picture, ignoring the cue's vertical position. |
| **Stereoscopic 3D depth of subtitles** | At **0**, subtitles appear at screen depth. Higher values make them appear closer to the viewer. This works with either placement. |

The placement choice is visible when **Kine VR Video Player (internal)** is selected as the VR player. Recognized 3D subtitles keep their authored placement and depth regardless of these settings. For example, on a Blu-ray with authored subtitle depth offsets, increasing the depth setting does not add a second offset.

## Appearance

For ordinary **text subtitles** such as SRT and ASS, Kine uses the selected font, font size, bold or italic style, text colour and opacity, and border colour and size. The VR player uses its own size scale, so a given font size need not look identical to 2D Kodi. **PGS subtitles** are pictures rather than text: changing the font or text colour cannot restyle them.

| Setting | Limitation in VR |
| --- | --- |
| **Subtitle position and vertical margin** | When a cue has no usable vertical position, the fallback supports top or bottom placement and a margin. It does not distinguish *inside* from *outside* or reproduce Kodi's manually calibrated position. |
| **Blur** | Not applied. A text border is supported, but configurable blur is not. |
| **Background type, colour and opacity** | Kine does not draw the configurable background box behind text. |
| **Shadow colour, opacity and size** | Kine does not draw the configurable text shadow. |
| **Override subtitles fonts / Override subtitles styles** | These switches do not control VR rendering. Ordinary text uses Kine's selected font and styling; recognized authored stereo ASS uses a separate renderer. |
| **Character set** | The VR player does not use Kodi's selected character set to decode subtitles. |

## Track selection and timing

Kine uses the saved subtitle on/off state and an explicitly selected track when available. If no track was saved, it supports a **specific preferred subtitle language**. Kodi's special language choices, such as **Forced only** and **None**, are not passed to VR as track-selection rules. To start a video with subtitles off, use its saved subtitle on/off state rather than relying on the language preference.

- **Hearing-impaired subtitles:** Kine does not use this preference to choose between tracks in the same language. You can still select the desired track manually.
- **Closed captions:** The VR player does not use Kodi's **Enable parsing for closed captions** switch. A caption track already exposed by the playback backend can still be available. The **Text alignment** setting for captions is not applied; ordinary VR text is centered horizontally.
- **Subtitle delay:** The built-in VR player does not apply Kodi's subtitle timing offset.
- **Subtitle downloads:** There is no subtitle search or download dialog in VR. Download services, download languages, storage location, pause-on-search, and automatic download of the first result apply to the 2D interface, not VR playback.

See also: [3D Video Detection and VR Playback](https://github.com/vkapartzianis/xbmc/wiki/3D-Video-Detection-and-VR-Playback).
