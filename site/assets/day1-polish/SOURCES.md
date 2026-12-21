# Initial-day scene assets

These files are scoped to the first-day outing, night chapter and return coach, under `assets/day1-polish`.

| Shipped file | Source | Treatment |
| --- | --- | --- |
| `woodwind-call.wav`, `woodwind-broken.wav` | [Versilian Studios Chamber Orchestra 2 CE, Flute](https://github.com/sgossner/VSCO-2-CE/tree/440300901dfe9275fd84e0b7763af1f8443ae62e/Woodwinds/Flute) ([CC0](https://github.com/sgossner/VSCO-2-CE/blob/440300901dfe9275fd84e0b7763af1f8443ae62e/LICENSE)) | Original three-note phrase and shortened variant, `tools/render-day-one-flute.py` |
| `five-names.m4a`, `one-chair.m4a`, `one-desk.m4a`, `rice-half.m4a`, `count-again.m4a`, `no-answer.m4a` | Original score recorded with [VCSL](https://github.com/sgossner/VCSL/tree/c1ea7bcc3c7309650ab0da9d15c9cd1fbc4a4c7e/Chordophones) by Versilian Studios, [CC0](https://github.com/sgossner/VCSL/blob/c1ea7bcc3c7309650ab0da9d15c9cd1fbc4a4c7e/LICENSE) | Piano and folk harp. tools/render-reply.mjs, 24 kHz stereo AAC |
| `heel-0.wav` to `heel-2.wav`, `heel-4.wav`, `heel-6.wav` | [Kenney RPG Audio](https://kenney.nl/assets/rpg-audio), CC0, footstep00–02.ogg, footstep04.ogg, footstep06.ogg | Band-limited heel layer at 24 kHz for PC free walking, tools/bake-heel.mjs |
| `bowl-set-down.wav` | Original synthesis, no samples | Ceramic resonance with wood contact, `tools/render-day-one-pottery.py` |
| `lantern-strings.wav` | Original synthesis, no samples | Plucked strings, `tools/render-day-one-strings.py` |
| `rice-crust.wav`, `wood-pair.wav`, `rest-sticks.wav` | [Kenney RPG Audio](https://kenney.nl/assets/rpg-audio), CC0, `chop.ogg`, `cloth1.ogg`, `metalClick.ogg`, `metalPot3.ogg` and original synthesis | Individually edited transients and wooden resonances mixed at 32 kHz, tools/bake-supper-foley.mjs |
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

## Re-rendering the two classmates’ theme

At the VCSL revision above, put these WAVs in one directory. Run `node tools/render-reply.mjs <directory> [ffmpeg path]` in VillageWebMock. No film score or recording of an existing song was used.
* Zithers/Grand Piano, Kawai/Sustains/GPiano_sus_{D2,F#2,A#2,D3,E3,A#3,D4,E4,A#4}_v1_rr1_Player.wav
* Composite Chordophones/Folk Harp/EWHarp_Normal_{D3,A#3,D4,E4,A#4,C5}_v2_RR1.wav

## Iris prompt

Create a single square 1024x1024 original CGI flat material texture for the iris surface of a cosmic apparition in a game. Straight-on unlit albedo texture viewed orthographic with no perspective, no lighting, NO centered black pupil; a separate shader will provide the pupil, glint and dark aperture. This is a MATTE iris macro specimen, dark copper brown, desaturated cool pewter fibres interleaved with black-red creases, natural irregular radial weathering like fibres in an iris, striking outer darker limbic ring, vein-like fine details distributed in irregular sections. Central radial origin precisely at (50%,50%), growing organically all the way toward the outer edges with visually continuous opaque background. Squared image filled to borders, with the outer dark ring seen around radius 46% of image width. Apply subtle asymmetry in densities and colors that reads clearly at 60 pixels. Single texture tile. No eye outline, no sclera, no eyelids, no eyebrows, no anatomy beyond this material, no graphic dots, no text or labels, no palette samples, no logo, no reflection nor highlights, no bright neon, no external franchise references. Detailed AAA-style photographed material quality, earthy physical surface. The colors must stay dark and nuanced rather than bright orange.

- approach.jpg / promise.jpg — 2026-12-13、ゲーム内のバスと既存キャストから撮ったPC起動画面用スチル。Unityの演出データを本編のプレビューで読み、カメラのみ撮影用に変更。外部画像の追加なし。既存資産と同じプロジェクト内利用に限る。撮影記録は day1-performance-20261213/coverB と cover-poses.json を参照。

## 2026-12-13　室内での歩行と戸

- [Kenney RPG Audio](https://kenney.nl/assets/rpg-audio)（[作者配布元](https://opengameart.org/content/50-rpg-sound-effects)、CC0 1.0）から doorOpen_2、cloth4、cloth3、bookPlace3、bookPlace1、bookClose、chop、metalLatch の一部分を利用。前工程で取得済みの同じアーカイブの OGG フォルダを使用した。
- tools/bake-room-foley.mjs で擦過音とガラス・木部の共鳴を自作し、元の音の速度、長さ、周波数を変えて合成。inn-rail.wav、paper-rail.wav、school-rail.wav、reed-0.wav、reed-1.wav。24 kHz、16 bit、モノラル。建物別の短い反射音は src/indoor-hearing.js が合成し、実際の空間の録音ではない。

## 12月13日　風鈴と短冊

- glass-rim.wav と wind-strip.wav は tools/bake-breeze.mjs で生成した独自の効果音。外部録音なし。32 kHz 16 bit モノラル。二つのずれた共振、接触時の雑音、短冊の擦過と木の部屋の初期反射を計算。建具の共振を強調した別案は使用していない。
- Unityの「音」で受付、客室、教室、廃村の宿に配置。ガラスと短冊はそれぞれ単独で調整できる。公開物に第三者の映像や劇伴は含めない。

## 12月17日　鳥居から聞く時計台

tower-bell.wav は tools/bake-valley-bell.mjs で生成。外部の録音・サンプル・モデルなし。32 kHz、16 bit、モノラル。打点の雑音、わずかに音程の異なる共振と高い音が先に消えていく様子、屋根や対岸からの反射を合成。Unity Timeline の 53_villageGate（時計台）の音響トラックから開始、速度、左右、音量を調整できる。

## 12月17日　五人の試し撮り

self-timer.wav と shutter.wav は tools/bake-camera.mjs で生成。32 kHz、16 bit、モノラル。タイマーの立ち上がりと減衰、二つの幕の擦れとばねの戻りを合成した。tools/room-foley.mjs の初期反射と雑音を使用。外部録音や既存機器のサンプルは含まない。音源頭の80ミリ秒は再生準備用。38_innSupper と 41_ruinsSearch の Unity Timeline 音響トラックから配置、音量、パン、速度を編集できる。

## 12月17日　広場の消灯

wick-breath.wav は tools/bake-paper-hush.mjs と tools/room-foley.mjs で紙の収縮、糸と木枠の接触、空気の動きを合成した。外部サンプルなし。32 kHz、16 bit、モノラル。19・26・33・37の各 Unity Timeline の「提灯｜紙が鳴り糸が緩む」から時刻、音量、パン、速度を変更できる。

## 12月17日　森の祠

touch-stone.wav と stone-rend.wav は tools/bake-stone-rend.mjs を使った新規の合成音。指と石が触れてから、石の割れ、地鳴り、小さな破片と余韻へと音を移す。tools/room-foley.mjs で初期反射を加えた。モノラル、32 kHz、16 bit。外部サンプルは含まない。40_shrineContact の音響クリップで時刻、音量、左右の移動、フェードを調整できる。

## 12月18日　桔梗

`kikyo/` の AAC 17本は `tools/render-bellflower.mjs` で制作。写真を撮る夕食から誰もいない宿への組曲には上記 VCSL の Kawai と Folk Harp の単音を使用。crust、face、smile、fifth-place、paper、echo、no-one、out-of-frame の8曲はオリジナル。夕食では連弾する旋律から、帰着時に返事の音を一つずつ抜いています。

chopstick、kitchen、lens、page、shard、sleeve、tatami、through-stone、west-window の9本は上記の Kenney RPG Audio（cloth1.ogg、metalPot2.ogg、bookPlace3.ogg）、Stek59 と teadrinker の風、既存の bowl-set-down、glass-rim、rest-sticks、wind-strip、shutter、paper-rail と独自合成を組み合わせています。楽器・追加の原音とも上記の CC0 の出典を参照。4空間のインパルス応答は `src/direction/acoustics.js` による独自合成です。

音源を作り直す場合は前掲の VCSL の WAV と3本の OGG を同じフォルダーに置き、VillageWebMock で `node tools/render-bellflower.mjs <原音フォルダー> <ffmpeg.exeのパス>`。再生位置、音の距離、残響は Unity Timeline の音響クリップを使用します。桔梗の切り絵と3Dの花・花片も本作のために制作しました。参考画像自体は含みません。

## 12月18日　窓側

`window/` の19本は `tools/render-window.mjs` で制作。楽器に前掲の VCSL の Kawai と Folk Harp の単音を使いました。passing、waking、count-us、underlining、save-a-seat、the-gap、far-bank、by-the-window、bring-her-back は本作のための曲です。手帳をたたく三拍と、空いた席で最後の一音を待つ間に共通の音を使いました。

knock-1～3、ink、pen、slide、floorboard、mouth-of-tunnel、follow、bag には前掲の Kenney RPG Audio の bookPlace1、bookPlace3、metalClick、doorClose_2、doorClose_3、metalLatch、cloth2 の OGG、qubodup のバス、teadrinker の風、既存の rest-sticks、paper-rail、seat-creak、glass-rim、leaf-gust と独自の筆触・楽器音を使用。原音の出典と CC0 表記は上の一覧を参照してください。録音機からの歌声は [台詞の配役と加工](../day1-voices/CREDITS.md) に記載しています。

原音は前掲の「桔梗」と同じフォルダーに置き、VillageWebMock で `node tools/render-window.mjs <原音フォルダー> <ffmpeg.exeのパス>` を使います。人影の切り絵、手帳のスケッチと録音機も本作のために制作しました。

## 初日の同席者、近くの衣擦れ

`../seatmates/` の `sleeve-pad.wav`、`sleeve-tip.wav`、`cuff.wav`、`stitch.wav`、`shoulder.wav`、`seat.wav` は、上記 [Kenney RPG Audio](https://kenney.nl/assets/rpg-audio) の `cloth3.ogg` と `dropLeather.ogg`（CC0 1.0）を元にした手元の `cloth-fold.wav` と `ground-impact.wav` の一部を加工し、布を擦る音と押した時の振動を合成したもの。音声は含まない。24 kHz モノラル PCM。再生成は `node tools/bake-seatmates.mjs`。左右の定位と距離、音量、発音位置は Unity Timeline の音響トラックで指定する。

### 寄り道の録音機と拳

同じ制作環境で `../seatmates/knuckles.wav` は革の短い接触に布の擦れと手の低い響きを重ねました。`latch-in.wav` と `latch-out.wav` は録音機の押し込みと戻りでばねの二段目の間隔を変えたものです。上記 Kenney の CC0 1.0 の録音を加工し、本作のために合成した音を使用。再生成は `node tools/bake-seatmates.mjs`。手帳の再生は Timeline にある蓮の音声を参照し、別テイクや後付けの声の加工はありません。
