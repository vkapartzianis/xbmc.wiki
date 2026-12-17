Turn your head to the right during a conversation in a movie. With Kine's default settings on Quest, centred dialogue still sounds straight ahead. With **Screen-relative spatialization** active, the voices stay at the screen, now to your left.

**You don't need to enable screen-relative spatialization to hear surround sound or play a Dolby Atmos soundtrack.**

## Choose how the sound moves

Open **Settings > System > Audio > Kine audio > Screen-relative spatialization**. If you don't see the option, set the settings level to **Standard** or higher.

| Setting | Kine's 2D window | Kine's built-in VR player |
| --- | --- | --- |
| **Disabled** (Quest default) | The sound turns with your head instead of following the window. | The sound turns with your head. |
| **Auto** | Horizon OS decides whether the sound follows the window. | Horizon OS decides. Sound may still turn with your head. |
| **Enabled** | The sound can follow the window if Horizon OS allows it. | Kine asks the headset to keep the sound aligned with the movie screen as you turn or recenter. |

**Stop and reopen the movie after changing this setting.** The VR column applies even to a 2D movie opened with **Play in VR**. External VR players use their own audio settings.

### In the 2D window

To make voices follow the window, choose **Auto** or **Enabled** in Kine. Then open **Settings > Audio** on your Quest and check that [Spatial Audio is allowed for Kine](https://www.meta.com/en-gb/help/quest/172903867975450/). Kine's **Enabled** option can't override the headset's per-app switch.

Try moving the window to your left while facing straight ahead. If the sound follows the window, dialogue should now come from your left.

### In the built-in VR player

Choose **Enabled** for the effect of listening to speakers in a cinema:

- **Mono:** The voice comes from the centre of the screen.
- **Stereo:** The virtual speakers stay to the left and right of the screen's centre.
- **Surround (5.1, 7.1 or 7.1.4):** Dialogue in the centre channel stays aligned with the screen. As you turn, the rest of the soundtrack keeps its direction relative to the screen too.

To test it, turn your head during a scene with steady dialogue. Then face a different direction and hold the **Meta button** to recenter. The voices should move with the screen to its new position.

If screen-relative sound isn't available, Horizon OS decides where to place the sound, just as it does with **Auto**. For this test, start the movie from Kine. If another app launches the VR player without specifying an audio preference, the player uses **Auto**.

## Surround sound and Dolby Atmos

An ordinary 5.1 soundtrack can make rain sound like it's falling all around you, even with screen-relative spatialization **Disabled**. Horizon OS can convey direction through small differences in what each ear hears. Two headphone channels don't mean the movie was decoded as plain stereo.

### Why does an Atmos movie sometimes say 5.1?

Some [Dolby Digital Plus Atmos](https://developers.meta.com/vr/essentials/horizon-os-audio/) tracks include a compatible 5.1 mix. Kine may show **5.1** in the file details even when the headset's Dolby decoder can use the extra Atmos information to produce **7.1.4**: seven ear-level channels, one bass effects channel and four height channels.

### Should I change the other audio settings?

For most movies, leave the Quest defaults in place. These settings affect **2D playback only**. Switch the settings level to **Expert** to see all three.

| Setting | Quest default | What it does |
| --- | --- | --- |
| **Number of channels** | **7.1** | Sets the usual speaker layout. It doesn't cap a preserved 7.1.4 soundtrack at 7.1. |
| **Dolby Atmos decoding (MediaCodec)** | **On** | Lets Kine use the headset's Dolby decoder for supported Dolby Digital Plus Atmos tracks. |
| **Preserve Android MediaCodec PCM channel layout** | **On** | Keeps the speaker assignments supplied by the decoder instead of remixing them to the usual layout. |

The built-in VR player chooses its own decoder. For most videos it can use the headset's Dolby decoder for Dolby Digital Plus Atmos. For MVC Blu-ray 3D discs and MVC MKV files, it uses software decoding instead. You can still use screen-relative sound, but don't expect the same Atmos height effects from every format.

See also: [3D Video Detection and VR Playback](https://github.com/vkapartzianis/xbmc/wiki/3D-Video-Detection-and-VR-Playback).
