<div align="center">

<img src="docs/logo.svg" width="80" alt="">

# tdarr-av1-flow

**Re-encodes films, shows and anime to AV1, and keeps the original when the new file doesn't hold up.**<br>
One [Tdarr](https://github.com/HaveAGitGat/Tdarr) flow that checks every result before it replaces anything.

[![Flow version](https://img.shields.io/badge/flow-v19.5.1-ffd24a?style=flat-square&labelColor=1d2326)](av1-flow.json)
![Encoders](https://img.shields.io/badge/encodes_on-Intel_%C2%B7_NVIDIA_%C2%B7_CPU-ffd24a?style=flat-square&labelColor=1d2326)
![Quality check](https://img.shields.io/badge/checked_with-SSIMULACRA2-ffd24a?style=flat-square&labelColor=1d2326)
![Made for](https://img.shields.io/badge/made_for-Tdarr_in_Docker-ffd24a?style=flat-square&labelColor=1d2326)

[What it does](#what-it-does) ·
[Install](#install) ·
[Settings](#settings) ·
[How it works](#how-it-works) ·
[Limits](#limits) ·
[Credits](#credits)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/flow-dark.svg">
  <img src="docs/flow-light.svg" width="860" alt="The five steps: look, try, encode, check, replace. Each of the first four can end with the original staying in place.">
</picture>

</div>

<br>

> [!IMPORTANT]
> This flow replaces files in your library. In the files it rewrites, it keeps only **English, Ukrainian and Russian**
> audio and subtitles, plus **Japanese** audio in anime. [Set your own languages](#languages) first, and start with
> copies of a few files.

## What it does

- **Finds the right quality for each file.** It encodes a few short clips, scores them against the source and picks the
  smallest setting that still looks right. Film grain gets more bits, clean animation fewer.
- **Checks the finished file too.** Size, running time and 40 frames are compared with the original. If anything is off,
  the original stays.
- **Leaves good files alone.** AV1, low bitrates, HDR10+ and interlaced video are not re-encoded.
- **Converts Dolby Vision 7 to 8.1** without touching the picture, so an Apple TV 4K plays it as Dolby Vision.
- **Sorts the tracks.** Languages you don't want go, and commentary moves to the end. Anime plays in Japanese with English
  subtitles by default.
- **Tells the right Sonarr or Radarr.** One of each is enough, and extra ones for 4K and anime work too.
- **Has a plan B.** If the GPU fails, the CPU takes over. Problems can be sent to Discord.

### What happens to which file

| In your library | What the flow does |
| --- | --- |
| Already AV1 | Leaves it alone |
| Below the [bitrate limit](#bitrate-limits) | Leaves it alone |
| HDR10+ | Leaves it alone, because the encoders would lose the HDR10+ data |
| Interlaced | Leaves it alone, because AV1 has no interlaced mode |
| Dolby Vision 7 in an MKV | Converts it to profile 8.1. The picture is copied, but the enhancement layer is dropped |
| Other Dolby Vision | Leaves it alone |
| **Everything else** | Re-encodes it to AV1 in an MKV, if that saves at least a quarter of the video and passes the check |

<sub>"Leaves it alone" has one exception: if the wrong audio or subtitle track plays by default in an MKV, that setting is
corrected in place. No track is removed and nothing is rewritten.</sub>

## Install

### You need

| What | Notes |
| --- | --- |
| **Tdarr in Docker** | With a normal (mapped) node. Its images already have the right ffmpeg and MKVToolNix |
| **An AV1 encoder** | Intel Arc or Core Ultra, or NVIDIA RTX 40 and newer. A CPU works too, but slowly |
| **[ssimulacra2_rs](https://github.com/rust-av/ssimulacra2/tree/main/ssimulacra2_bin)** | Scores the quality. Without it every encode is thrown away |
| **[dovi_tool](https://github.com/quietvoid/dovi_tool/releases)** | Converts Dolby Vision 7. Leave it out to keep those files as they are |
| **Sonarr, Radarr, Discord** | Optional |

### 1. Add the two tools

Put `ssimulacra2_rs` and `dovi_tool` into one folder on the server, make both executable with `chmod +x`, and mount that
folder as `/tools` in the container that runs your Tdarr node:

```
-v /path/to/tools:/tools:ro
```

Then check that they start inside the container. Use your container's name instead of `tdarr`:

```bash
docker exec tdarr /tools/ssimulacra2_rs --version
docker exec tdarr /tools/dovi_tool --version
```

<details>
<summary>Where to get them</summary>
<br>

- **dovi_tool:** download the `x86_64-unknown-linux-musl` build from its
  [releases](https://github.com/quietvoid/dovi_tool/releases).
- **ssimulacra2_rs:** there is no download, it is built with [Rust](https://www.rust-lang.org/tools/install). This flow
  only compares images, so the video part and its extra packages can be left out:

  ```bash
  cargo install ssimulacra2_rs --no-default-features
  ```

  The program is then in `~/.cargo/bin`. If the container answers with `GLIBC_... not found`, it was built on a newer
  system than the one in the container. Build it on an older one, or with `--target x86_64-unknown-linux-musl`.

</details>

### 2. Import the flow

Open [`av1-flow.json`](av1-flow.json) and copy it with the **Copy raw file** button. In Tdarr, go to **Flows**, click
**Flow +**, scroll down to **Import JSON Template** and paste it there.

### 3. Enter your servers

Go to **Tools → Global Variables** in Tdarr and add the ones you use. All of them are optional, and an app without a host
is skipped.

| Variables | For |
| --- | --- |
| `radarr_host`, `radarr_api_key` | Radarr |
| `sonarr_host`, `sonarr_api_key` | Sonarr |
| `radarr_4k_host`, `radarr_4k_api_key` | A second Radarr for 4K |
| `sonarr_4k_host`, `sonarr_4k_api_key` | A second Sonarr for 4K |
| `radarr_anime_host`, `radarr_anime_api_key` | A separate Radarr for anime |
| `sonarr_anime_host`, `sonarr_anime_api_key` | A separate Sonarr for anime |
| `discord_webhook` | Messages about problems and Dolby Vision conversions |

A host is the full address, for example `http://radarr:7878`. The API key is in Sonarr and Radarr under
**Settings → General**.

### 4. Turn it on

[Set your languages](#languages). Then open the library's **Transcode Options**, turn on **Flows** and pick this one. Use a
**GPU worker** for Intel and NVIDIA, since a CPU worker always encodes on the CPU.

> [!TIP]
> Start with a small library that holds copies of a few files, and read the job reports. The flow writes down why it kept
> or replaced each file.

## Settings

Click a node in Tdarr to see its code. The values to change are at the top, with notes on how they were found.

### Languages

Three nodes hold the same `LANGUAGE CONFIG` block. **Change all three the same way:**

- **Language Filter + Default Tracks**
- **Needs Language Cleanup?**
- **Needs Language Cleanup? (after DV convert)**

To keep German as well, for example, add a line for it and put `...DE` into the lists:

```js
const DE  = ['ger', 'deu', 'de', 'de-de', 'german'];

const PROFILES = {
  anime:  { audio: [...JA, ...EN, ...UK, ...RU, ...DE], subtitle: [...EN, ...RU, ...UK, ...DE] },
  normal: { audio: [...EN, ...UK, ...RU, ...DE], subtitle: [...EN, ...UK, ...RU, ...DE] },
};
```

> [!WARNING]
> Add the original languages you care about too. As it is, a French film that also has an English dub loses its French
> track.

If a file has no main audio in any of your languages, all of its audio stays. Tracks without a language stay as well. The
order of the tracks is set in **Reorder Streams**.

### Bitrate limits

Video below these limits is not re-encoded. They are in **Bitrate + DV + HDR10+ Gate** as `THRESHOLDS`.

| | Up to 1080p | 1440p and 4K |
| --- | ---: | ---: |
| **Anime** | 4 Mbps | 10 Mbps |
| **Shows** | 12 Mbps | 25 Mbps |
| **Films** | 18 Mbps | 25 Mbps |

The path decides what a file is. **Anime** has a folder starting with "anime" in it, a **show** has a folder like
`Season 01` or an `S01E01` in its name, and the rest are **films**.

### Quality

| Setting | Default | Node | Name in the code |
| --- | --- | --- | --- |
| Score the test clips must reach | 82 | Adaptive Quality | `TARGET` |
| Score the finished file must reach | 80 | Quality Gate | `MIN_SCORE` |
| Largest video worth keeping | 75% of the source | Adaptive Quality, Small Enough? | `MAX_RATIO` |
| Quality on NVIDIA, and where the search starts on Intel | 19 | both Set Quality nodes | `NORMAL_QUAL`, `ANIME_QUAL` |
| Quality on the CPU | CRF 24, preset 8 | Custom Arguments in the CPU pipeline | `-crf 24 -preset 8` |

Scores are from [SSIMULACRA2](https://github.com/cloudinary/ssimulacra2). On its scale 70 is high quality, and at 90 the
difference is very hard to see. `lp=3:pin=3` in the CPU node keeps the encoder to three cores. Raise or remove that if
yours has more to spare.

## How it works

Blue labels in Tdarr's editor mark these steps. **Try** is the **Adaptive Quality** node in the Intel pipeline.

1. **Look.** The flow reads the codec, bitrate, HDR type and scan type, and sends files that wouldn't gain anything
   straight to the end. In HDR files it also looks at frames from three points of the video, because that is where HDR10+
   is stored.
2. **Try.** On Intel, five clips of about 8 seconds are encoded at a trial quality and scored. Up to four rounds find the
   smallest setting that reaches 82 points. The result is remembered per show, so the next episode starts close to it. If
   nothing reaches 82, or too little would be saved, the flow stops here, before the long encode.
3. **Encode.** On Intel, on NVIDIA, or on the CPU if the GPU fails. Audio is copied. Subtitles are copied too, except
   MP4 text subtitles, which become SRT because MKV can't hold them.
4. **Check.** The new file must be small enough and as long as the original. Then eight frames at each of five points are
   scored. The best and the worst point don't count, so a single black scene can't decide it. Below 80 points, or without
   a score, the original stays.
5. **Replace.** The new file takes the original's place. Then the Sonarr or Radarr that has the file rescans it and names
   it by your naming scheme. 4K files go to the 4K ones first. If one is offline, the job still finishes.

**Why the test clips?** Grainy film and clean animation need very different settings. With one fixed quality, grainy shows
failed the check 126 times in nine days on my server, about 27 hours of encoding for nothing. Anime passed easily at about
half its size.

## Limits

- **Version 19.5 is new.** It has been tested in a simulator, but not yet on a live server. See
  [how it was tested](#how-it-was-tested).
- **The quality search runs on Intel only.** NVIDIA uses a fixed number that was measured on Intel, and the CPU uses a fixed
  CRF. Both still have to pass the check.
- **AMD GPUs are not used.** Those nodes encode on the CPU.
- **HDR scores are less exact.** Frames are converted to SDR before they are scored.
- **It needs Tdarr's Docker images.** A plain install has no `tdarr-ffmpeg` command, which this flow uses.
- **Rejected files are not remembered.** If you queue one again, it is encoded again.
- **Hard links break.** The new file is a new copy, so a download that is still seeding keeps its own space.
- **Embedded cover art is dropped** from files that are re-encoded.

### How it was tested

The real Tdarr plugins ran against stand-ins for ffmpeg, MKVToolNix, the scorer, Sonarr, Radarr and Discord: 152 scenarios
compared with the version before, hundreds of random files, and every combination of Sonarr and Radarr being set up,
offline or unaware of the file. Earlier versions of the flow ran on a live Intel server.

Something went wrong with one of your files? Please [open an issue](https://github.com/flikzzio/tdarr-av1-flow/issues) with
the job report. Remove your server addresses first.

<details>
<summary><b>What changed in 19.5</b></summary>
<br>

- A new file that was cut short no longer replaces the original.
- Commentary and tracks without a language no longer count as your audio, and commentary is always last.
- 4K files are announced to the 4K Sonarr and Radarr first.
- A Sonarr or Radarr that is offline no longer fails the job. One that isn't set up is skipped.
- A CPU encode after a failed GPU encode counts as a success.
- A missing GPU encoder is reported to Discord.
- Interlaced video is left alone.
- Wrong bitrate tags are ignored, and old ones are removed from new files.
- Subtitles named S&S, Forced or Commentary are no longer taken for dialogue.
- NVIDIA and CPU encodes must save at least a quarter too.
- Cover art no longer turns into a second video track.
- 19.5.1: The nodes are sorted into labelled sections. The flow does the same as 19.5.

</details>

## Credits

The flow grew out of [FineWolf's Unified AV1 QSV/NVENC/CPU flow](https://gist.github.com/FineWolf/85252e17188b90f69d476dcdb1c8a2f5).
Its frame is still in there: the three encoder pipelines, the CPU fallback and the file size check. Scoring is done by
[ssimulacra2_rs](https://github.com/rust-av/ssimulacra2) and the Dolby Vision conversion by
[dovi_tool](https://github.com/quietvoid/dovi_tool).

<sub>Unofficial, not affiliated with Tdarr.</sub>
