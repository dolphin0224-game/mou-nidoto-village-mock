# Initial-day scene assets

These files are scoped to the first-day outing, night chapter and return coach, under `assets/day1-polish`.

| Shipped file | Source | Treatment |
| --- | --- | --- |
| `woodwind-call.wav`, `woodwind-broken.wav` | [Versilian Studios Chamber Orchestra 2 CE, Flute](https://github.com/sgossner/VSCO-2-CE/tree/440300901dfe9275fd84e0b7763af1f8443ae62e/Woodwinds/Flute) ([CC0](https://github.com/sgossner/VSCO-2-CE/blob/440300901dfe9275fd84e0b7763af1f8443ae62e/LICENSE)) | Original three-note phrase and shortened variant, `tools/render-day-one-flute.py` |
| `bowl-set-down.wav` | Original synthesis, no samples | Ceramic resonance with wood contact, `tools/render-day-one-pottery.py` |
| `lantern-strings.wav` | Original synthesis, no samples | Plucked strings, `tools/render-day-one-strings.py` |
| `supper-crockery.wav` | Kenney RPG Audio, `metalPot2.ogg` | Mono PCM, 24 kHz |
| `cloth-fold.wav` | Kenney RPG Audio, `cloth3.ogg` | Mono PCM, 24 kHz |
| `old-door.wav` | Kenney RPG Audio, `doorOpen_2.ogg` | Mono PCM, 24 kHz |
| `seat-creak.wav` | Kenney RPG Audio, `creak2.ogg` | Mono PCM, 24 kHz |
| `ground-impact.wav` | Kenney RPG Audio, `dropLeather.ogg` | Mono PCM, 24 kHz |
| `bus-idle.m4a` | qubodup, Bus Motor/Engine Sound Loop, Freesound 54909 | 33–840 Hz filtered, mono AAC |
| `bus-prelap.wav` | qubodup, Bus Motor/Engine Sound Loop, Freesound 54909 | Filtered 1.4 s excerpt, enveloped, mono PCM |
| `inhale.wav` | guitargeorge-2, Inhale.wav, Freesound 608216 | Band-limited, short fades, mono PCM |
| `exterior-wind.m4a` | teadrinker, wind_forest_08_strong_l_01.wav, Freesound 403051 | Outdoor stereo field recording, 15-second filtered loop with crossfaded seam |
| `leaf-gust.wav` | Stek59, Autumn wind and dry leaves.wav, Freesound 457318 | 1.75-second shaped excerpt, band-limited, mono PCM |
| `iris-fibres.webp` | Original material generated with the built-in Codex image tool | 512 × 512 WebP; the game shader supplies the shape, gaze, pupil and reflected light |

Audio is CC0 1.0. The Kenney download was taken from the author's OpenGameArt mirror. Freesound provided the HQ playback encodes of the CC0 recordings.

- [Kenney RPG Audio](https://kenney.nl/assets/rpg-audio) · [Author's OpenGameArt post](https://opengameart.org/content/50-rpg-sound-effects)
- [qubodup's bus recording](https://freesound.org/people/qubodup/sounds/54909/)
- [guitargeorge-2's breathing recording](https://freesound.org/people/guitargeorge-2/sounds/608216/)
- [teadrinker's wind recording](https://freesound.org/people/teadrinker/sounds/403051/)
- [Stek59's dry leaves recording](https://freesound.org/people/Stek59/sounds/457318/)
- [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

## Backward fall

The motion in `src/day1-fall-motion.json` is derived from Quaternius' CC0
Universal Animation Library, using KinemIQ's CC0 export
`Death_fall_backwards.glb` and the bind pose from `KinemIQ_Mannequin.glb`.
Only animation samples ship in the JavaScript bundle. The source mannequin
and GLB files are development inputs.

Run `node tools/convert-day1-fall.mjs <donor GLB> <mannequin GLB> src/day1-fall-motion.json`.
The download used here is revision `6a6edb5` of the KinemIQ dataset and the
GLB ZIP has SHA-256 `64ca5ab4a92c9da079c5e88ca509391b0a58a24ccf2a1307b16e2f0fc6b23ffc`.

- [Quaternius Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html)
- [KinemIQ GLB exports at revision 6a6edb5](https://huggingface.co/datasets/Kinemiq/free-game-animations/tree/6a6edb5)

## Iris prompt

Create a single square 1024x1024 original CGI flat material texture for the iris surface of a cosmic apparition in a game. Straight-on unlit albedo texture viewed orthographic with no perspective, no lighting, NO centered black pupil; a separate shader will provide the pupil, glint and dark aperture. This is a MATTE iris macro specimen, dark copper brown, desaturated cool pewter fibres interleaved with black-red creases, natural irregular radial weathering like fibres in an iris, striking outer darker limbic ring, vein-like fine details distributed in irregular sections. Central radial origin precisely at (50%,50%), growing organically all the way toward the outer edges with visually continuous opaque background. Squared image filled to borders, with the outer dark ring seen around radius 46% of image width. Apply subtle asymmetry in densities and colors that reads clearly at 60 pixels. Single texture tile. No eye outline, no sclera, no eyelids, no eyebrows, no anatomy beyond this material, no graphic dots, no text or labels, no palette samples, no logo, no reflection nor highlights, no bright neon, no external franchise references. Detailed AAA-style photographed material quality, earthy physical surface. The colors must stay dark and nuanced rather than bright orange.
