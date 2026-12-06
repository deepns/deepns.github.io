---
title: "Finding Instrumental Stretches in Indian Film Songs - Part 1"
categories:
    - Tech
tags:
    - ai
    - audio
    - source-separation
    - gpu
    - python
    - gcp
toc: true
---

I wanted a pile of clips that contain music and no voice at all: no lyrics, no humming, no chorus, no ad-libs. Just the stretches in Indian film songs where the singer has stopped and the orchestra carries on. Interludes, openings, bridges.

Doing that by ear for a large library is out of the question, so I wanted a pipeline that takes a song and returns timestamps and cut clips for the voice-free parts.

This is part 1. It covers the plan, how I built the batch pipeline, what broke while getting it to run on a GPU, and what the first small run looked like. Part 2 will be about evaluation: whether the clips are actually voice-free, and how to find out.

## Start with research, not code

I didn't start by writing code. I had an AI research agent produce a plan first: which models separate vocals best, which methods detect voice-free regions, which tools output timestamps, and what the failure modes are for Indian music. The plan was explicitly research only; nothing had been run in bulk.

Here's what it recommended:

1. **Separate the vocals** with a RoFormer-class model (BS-RoFormer or Mel-Band RoFormer).
2. **Measure the vocal stem's level** frame by frame, in dB relative to the song's loudness. Smooth it, apply hysteresis, pad every voice region by 0.3 s, and keep only voice-free gaps of at least 3 s.
3. **Veto with a second, independent detector.** An audio tagger (PANNs) runs on the original mix. A stretch is kept only if the stem says silent *and* the tagger says no singing, humming, chanting or speech.

Three claims from the plan shaped everything that followed:

- **Separation beats classification.** In the cited paper, a plain RMS threshold on a separated vocal stem scored F1 0.949 with no training, while a trained network on the raw mixture scored 0.864.
- **Recall matters more than accuracy.** A voice frame the system misses turns into a contaminated "instrumental" clip. A false voice flag only loses some instrumental time. So every design choice leans toward precision of "no voice".
- **Speech VAD is the wrong tool.** Silero and pyannote are built for speech. Singing doesn't register.

The plan was also upfront about what it didn't know. Public separators are trained mostly on Western pop. Violin, flute and shehnai can look like a voice. And I found no public benchmark for voice detection in Indian film songs. Hold on to that last point, because it's the reason Part 2 exists.

The plan included one worked example: a single Tamil film song, run on CPU. It confirmed 29.8 s (11%) of the track as voice-free and flagged another 49.6 s (18%) as *disputed*, meaning the separator and the tagger disagreed. The separation alone took about 76 minutes on shared CPU cores, around 17x slower than real time. That settled where the real run had to go: onto a GPU.

## The pipeline

Per song, the pipeline does this:

```
song.mp3
  ├─► BS-RoFormer ──► vocal stem ──► RMS (50 ms win, 25 ms hop, dB vs mix p95)
  │                                   median 0.5 s ► hysteresis ► pad 0.3 s ► min 3 s
  │                                                        │
  │                                           candidate voice-free stretches
  │                                                        │
  └─► PANNs Cnn14 on the mix (2 s windows, 1 s hop) ──► AND-veto
                                                           │
              confirmed_instrumental ──► clips/        disputed_review ──► review_clips/
```

Each stretch ends up in one of two buckets:

- **confirmed_instrumental**: the stem is quiet and the tagger stays below the veto threshold (0.06).
- **disputed_review**: the two methods disagree. This also covers stretches where the stem has energy but the tagger hears no singing for at least 3 s. These go to a separate folder to be listened to, not trusted.

Every song also gets a `manifest.json` with the parameters, a CSV, and a plot. The clips are cut from the *original mix* with ffmpeg, not from the stem, and saved as FLAC. All thresholds live in one `config.yaml`, copied from the worked example, with a note to myself: *tune only after pilot*.

I kept the code as a small package: separator wrapper, stem-activity analysis, tagger wrapper, segment logic, cutting, plotting. It started as a port of the three reference scripts from the plan's example (`analyze`, `tag`, `finalize`).

## Running it at scale

For a batch this size you want a cheap GPU that you can start, forget and shut down. The setup:

- Songs and outputs live in cloud object storage (`data/`, `output/`, `logs/`, `models/`).
- One VM with a single NVIDIA L4, using a Spot instance first and falling back to on-demand.
- A startup script installs the pipeline, pulls the model weights, and starts the batch runner under systemd.
- The VM powers itself off when the queue is empty or idle for 20 minutes. A separate teardown script deletes it.

A few design choices, each driven by the fact that Spot VMs get taken away without warning:

- **Resumable per song.** Each finished song writes a `_DONE` marker. A restart skips everything already done.
- **Atomic-ish uploads.** Results go to a temporary prefix first, then to the final location, so a half-finished song never looks finished.
- **Retries and preemption handling.** Two retries per song, and the runner catches SIGTERM so it abandons the current song cleanly instead of fighting the host.
- **Guardrails against runaway cost.** A heartbeat file for idle detection, a hard max-hours timer, and a check in the provisioning script that refuses to create a second VM if one already exists.
- **Pinned artifacts.** The model weights' SHA-256 checksums are recorded after the first download, so a silently changed checkpoint fails verification.
- **A regression test.** The plan's worked example is checked in as a reference: the song and its expected manifest. A test compares live output against it, status and boundaries within 0.5 s. There are also a few GPU-free unit tests for the hysteresis logic using synthetic noise.

Gating the full run on a smoke test was deliberate. The README says the full batch must not run until the smoke set is approved.

## What broke

Most of my time went here. The commit history reads like a checklist of things that look trivial in a plan and aren't:

| Problem | Fix |
|---|---|
| Multi-word song titles broke `--only` filtering when passed through shell and VM metadata | Accept `+` as a stand-in for a space |
| Metadata values with commas, spaces and `+` got mangled when provisioning | Write each value to its own file and pass them with `--metadata-from-file` |
| Spot capacity wasn't available in the zone I picked | Retry Spot across several zones, then fall back to on-demand, with clearer messages |
| On-demand fallback can fail too | A zero global GPU quota blocks on-demand even if the region has capacity, so the script now says so instead of failing cryptically |
| `audio-separator` 0.49.1 failed against my numpy pin | It needs numpy 2, so I repinned |
| `diffq` wouldn't build on the VM | Install `build-essential` in the startup script |
| Separator crashed on device handling | It wants a `torch.device`, not the string `"cuda"` |
| Auto-shutdown wasn't reliable enough | Prefer `systemctl poweroff`, with `shutdown -h` as the fallback |
| VM ended up in a different zone than my config said | Teardown now discovers the VM's actual zone |

Two notes on that list:

- **The cost-related items weren't optional.** An idle GPU VM that doesn't shut itself down is the most expensive kind of bug here. I wanted shutdown to be a first-class feature and not an afterthought.
- **Pin versions *after* a working install.** My `requirements.txt` has comments telling the next reader to install the CUDA build of torch first, and not to let pip re-resolve it from PyPI over the top. That one sentence would have saved me an hour.

## The first run

I ran a smoke set on the L4: the reference song from the plan, plus seven songs from different films. Eight tracks, about 38.6 minutes of audio in total.

First, the good news. **The reference song came out identical on the GPU to the plan's CPU run:** 29.81 s confirmed, 49.56 s disputed. One song also ended up processed twice and gave identical numbers both times, so the pipeline is deterministic. That's the property you want from something you'll later tune against labels.

| Track | Length | Confirmed | Disputed | Wall time |
|---|---|---|---|---|
| Reference | 4:32 | 29.8 s (11.0%) | 49.6 s (18.2%) | 275 s |
| 2 | 5:02 | 77.5 s (25.7%) | 30.2 s (10.0%) | 280 s |
| 3 | 4:56 | 10.3 s (3.5%) | 77.9 s (26.3%) | 273 s |
| 4 | 5:03 | 34.5 s (11.4%) | 14.6 s (4.8%) | 280 s |
| 5 | 5:05 | 73.4 s (24.1%) | 22.8 s (7.5%) | 282 s |
| 6 | 4:39 | 26.3 s (9.4%) | 21.9 s (7.9%) | 281 s |
| 7 | 3:39 | 16.4 s (7.5%) | 5.5 s (2.5%) | 203 s |
| 8 | 5:38 | 15.0 s (4.4%) | 58.0 s (17.1%) | 314 s |
| **Total** | **38.6 min** | **283 s (12.2%)** | **280 s (12.1%)** | **36.5 min** |

Across the eight tracks, about 12% of the audio came out confirmed instrumental and another 12% disputed. The spread per song is huge: from 3.5% to 25.7% confirmed. Some songs are nearly wall-to-wall voice, and some have long orchestral passages.

## What surprised me

**The GPU run is roughly real time.** Eight tracks took 36.5 minutes for 38.6 minutes of audio, about 0.95x. The plan quoted 109x for this model on a high-end consumer GPU, and the plan's estimate for a library of this size was around 200 GPU-hours. At what I measured, the same library would take on the order of 20,000 GPU-hours. That's a hundred times off, and it changes whether this is a cheap weekend job or a real budget line.

The wall time scales almost linearly with song length: 203 s for the 3:39 song, 314 s for the 5:38 one. That points away from a fixed per-song startup cost, such as reloading a model, and towards work proportional to the audio. I haven't profiled it yet, so these are suspects and not findings:

- The plan's own recipe passes `--mdxc_overlap=2` to cut the number of forward passes. My config says `default`, and the plan warned that default overlap on RoFormer models means 4 to 6 times more passes.
- The GPU utilisation number in my logs is sampled *between* songs, so the 0% in the summary tells me nothing.
- Decoding, loading the mix several times, the tagger and the speech detector all run around the separator. I don't know how much of each song they take.

**"Disputed" is not a small bucket.** I'd mentally filed it as an edge case. It's as large as the confirmed bucket. The plan's own analysis of the reference song suggests why: in one stretch the tagger fires on what is probably violin or flute, and in others the stem has energy where the tagger hears nothing, which is either humming and chorus the tagger misses, or a lead instrument leaking into the vocal stem. Those are exactly the Indian-music failure modes the plan predicted, now showing up in my numbers.

**My veto threshold comes from one song.** The 0.06 value was chosen from a table built on the single worked example, using the *stem* as the reference and not human labels. At that setting the tagger caught 82% of the stem's vocal windows and wrongly flagged 3% of instrumental windows. The same table shows that the tagger's singing probabilities are small even in plainly sung passages (0.09 to 0.28), so the number can't be read as a probability, only as a knob.

## What I'd tell myself at the start

1. **Trust a plan's direction and re-measure its numbers.** The architecture held up. The speed estimate didn't.
2. **Build the shutdown path before the processing path.** Cost bugs on a GPU VM are the ones that cost real money.
3. **Make the pipeline reproducible before making it good.** Pinned weights, a checked-in reference song and a deterministic output let me change things later and know what moved.
4. **Keep the uncertain bucket.** Writing `disputed_review` clips to their own folder, instead of forcing a yes or no, is what makes the next step possible.

## What's next

So far I only know that the pipeline runs, finishes, and agrees with itself. I don't yet know whether a clip marked "confirmed instrumental" really has no voice in it, or how many real instrumental stretches I'm throwing away. Those are different questions, and the answers depend on human labels.

In Part 2 I'll cover evaluation: building a hand-labelled sample, measuring kept-time precision and segment contamination, listening to the disputed clips, and tuning the thresholds on labels instead of on one song. I'll also come back to the speed problem.
