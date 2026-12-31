---
title: "BS-RoFormer on an L4: Evaluating Instrumental Stretches - Part 2"
categories:
    - Tech
tags:
    - ai
    - audio
    - hobby
    - evals
    - python
    - gcp
toc: true
---

[Part 1]({{ site.url }}/tech/instrumental-stretches-part-1/) built a pipeline that takes an Indian film song and cuts the stretches with no voice: BS-RoFormer separates the vocal stem, a level detector finds the quiet gaps, and a PANNs tagger vetoes anything that still sounds like singing. The first GPU run showed that the pipeline finishes and agrees with itself. Whether a clip marked "confirmed instrumental" is actually voice-free was still open.

This part is the listening eval. I labeled a frozen sample of the clips by ear, scored the two output folders separately, and swept the tagger veto on the scores already stored in each song's manifest. The short version: on this sample, confirmed clips are almost all clean, and the disputed bucket is doing useful work for a different reason than I expected.

## The full run

After the smoke set in Part 1, I ran the rest of the library on the same L4 setup. 416 songs, about 30.0 hours of audio.

| Bucket | Clips | Time | Share of library audio |
|---|---|---|---|
| Confirmed instrumental | 1,456 | 15,284 s | 14.2% |
| Disputed, sent to review | 1,337 | 11,812 s | 10.9% |
| **Emitted** | **2,793** | **27,096 s** | **25.1%** |

The smoke set had already hinted at this: disputed time is the same order of magnitude as confirmed time. If the review folder is mostly leftover orchestra, I am throwing away a lot of usable audio. If it is mostly missed voice, the veto is doing its job and the confirmed folder is the one I can trust. Those are different pipelines. Labels decide which one I have.

Part 1 also left a speed problem on the table. That stays for a later post. This one is only about whether the clips are what they claim to be.

## A blind listening sample

There is no public benchmark for voice detection in Indian film songs, so I built a small one from my own outputs.

I drew 400 clips: 200 from `clips/` and 200 from `review_clips/`, with a fixed seed, then shuffled the 400 together. The review page plays one clip at a time. During listening it shows the clip number, the duration, and progress. The song, the folder, and the pipeline's decision stay hidden until I open the results view. After each clip I mark **Has voice** or **No voice**. Reloading the page keeps the marks.

I stopped at 125 of 400 and froze that set. The labeled subset is 61 confirmed clips and 64 review clips, from 107 songs. 275 clips in the sample are still unlabeled. I score the two folders separately, because the sample drew equally from each folder. Pooling them into one accuracy number would mix two different questions.

Two limits follow from how the sample was built:

- **It measures emitted clips only.** I never labeled the stretches the pipeline discarded as voice. This eval cannot say how much real instrumental time I threw away.
- **Stem thresholds stay frozen.** Vocal stems were deleted after each song, so I cannot retune the level detector from these labels. The tagger scores were stored, so the veto can be swept without another GPU run.

125 labels is a small set. One confirmed miss is already visible. I report counts next to rates, and I treat a one-clip gap as a single observation.

## Confirmed clips

On the 61 labeled confirmed clips:

| Metric | Value |
|---|---|
| Clean (`no_voice`) | 60 |
| Contaminated (`has_voice`) | 1 |
| Clip precision | 98.4% |
| Labeled time | 629.57 s |
| Clean time | 626.55 s |
| Kept-time precision | 99.5% |

Kept-time precision is the number I care about more. A 3-second miss and a 30-second miss are both one clip, and they are different amounts of bad audio. Here the one miss is 3.02 s, so the time score is higher than the clip score.

The miss is a short clip. PANNs scored it 0.029, well below the 0.06 veto. The stored stem peak inside the clip is −9.8 dB relative to the song's loudness, which is the highest such peak among all 1,456 confirmed clips. That stored number is the unsmoothed stem level. The detector itself runs on a 0.5 s median, so a brief spike can sit inside a stretch the smoothed detector still called quiet. I am leaving that as a description of the stored scores. It is the one confirmed clip in the labeled set that still had voice, and both detectors let it through.

By duration, the labeled confirmed clips look like this:

| Duration | Clips | Has voice | Clean |
|---|---|---|---|
| 3–5 s | 22 | 1 | 21 |
| 5–8 s | 9 | 0 | 9 |
| 8–10 s | 6 | 0 | 6 |
| 10–15 s | 8 | 0 | 8 |
| 15–20 s | 10 | 0 | 10 |
| 20–30 s | 5 | 0 | 5 |
| 30 s+ | 1 | 0 | 1 |

Every labeled confirmed clip of 5 s or longer was clean. The only contamination sat in the shortest bin.

## The disputed bucket

Part 1 kept `disputed_review` as a folder to listen to before trusting. On 64 labeled review clips:

| Label | Clips | Time |
|---|---|---|
| Still has voice | 16 (25%) | 102.21 s |
| Actually clean | 48 (75%) | 405.66 s |

Three quarters of the labeled review clips were clean. By time, voice takes 20.1% of the labeled review audio. The review folder is mixed, and most of the mix is leftover instrumental time.

The pipeline puts a clip in review for one of two reasons. I split the labeled review clips on the stored PANNs score:

| Reason | Labeled | Has voice | Clean |
|---|---|---|---|
| Tagger veto: stem quiet, PANNs ≥ 0.06 | 12 | 0 | 12 |
| Stem mismatch: stem has energy, PANNs < 0.06 | 52 | 16 | 36 |

That split is the finding. Every labeled tagger-veto clip was clean. All 16 review clips that still had voice were stem-mismatch cases, where the stem still had energy and PANNs stayed below 0.06. On this sample, the tagger veto is sending clean orchestra to review. The stem-mismatch path is the one that is catching missed voice, and it is also catching a lot of clean audio: 36 of those 52 clips were clean.

The 16 review clips with voice had PANNs scores from 0.023 to 0.058, all under the current veto. Their stored stem peaks ran from −20.4 dB to +0.8 dB. Fifteen of the 16 are under 10 s. One is 32.93 s.

| Duration | Review clips | Has voice | Clean |
|---|---|---|---|
| 3–5 s | 33 | 11 | 22 |
| 5–8 s | 13 | 3 | 10 |
| 8–10 s | 2 | 1 | 1 |
| 10–15 s | 5 | 0 | 5 |
| 15–20 s | 6 | 0 | 6 |
| 20–30 s | 4 | 0 | 4 |
| 30 s+ | 1 | 1 | 0 |

Short review clips are where the remaining voice sits. Longer labeled review clips were almost all clean, apart from that one 33 s stretch.

Twelve tagger-veto labels is a small slice. PANNs may still catch real singing on unlabeled clips. On the clips I labeled, the veto's mistakes were false alarms.

## Sweeping the veto

Part 1's 0.06 threshold came from one song, using the stem as the reference. I can now ask what happens if that knob moves, using the stored `panns_vocal_max` values.

The sweep is approximate, and the limits matter:

- Stem-mismatch review clips stay disputed at every threshold. Changing the veto would also rewrite those regions from tagger traces and deleted stems, which this sweep does not resimulate.
- Manifests store PANNs scores rounded to 3 decimals, so thresholds other than 0.06 compare against those rounded scores.
- Review clips stored as 0.060 stay disputed, because that rounded value can hide either a tagger veto or a stem-mismatch.

I left `config.yaml` at 0.06. The table is evidence for a later threshold choice.

| Veto | Labeled confirmed | Clip precision | Kept-time | Clean review clips promoted | Voiced review clips promoted | Library confirmed |
|---|---|---|---|---|---|---|
| 0.04 | 46 (405 s) | 97.8% | 99.3% | 0 | 0 | 8,420 s |
| 0.05 | 54 (536 s) | 98.1% | 99.4% | 0 | 0 | 12,103 s |
| **0.06** | **61 (630 s)** | **98.4%** | **99.5%** | **0** | **0** | **15,284 s** |
| 0.08 | 67 (712 s) | 98.5% | 99.6% | 6 | 0 | 17,670 s |
| 0.10 | 69 (739 s) | 98.6% | 99.6% | 8 | 0 | 18,875 s |
| 0.15 | 73 (821 s) | 98.6% | 99.6% | 12 | 0 | 20,233 s |

Lowering the veto throws away confirmed time. At 0.04, labeled confirmed time falls from 630 s to 405 s, and clip precision dips to 97.8%. The one contaminated confirmed clip has PANNs 0.029, so it stays confirmed until the threshold drops below that score. Tightening the veto from 0.06 to 0.04 leaves the miss in the confirmed set.

Raising the veto promotes review clips. Through 0.15, every labeled review clip that would move into `clips/` was clean. At 0.15, all 12 labeled tagger-veto clips promote, and library confirmed time rises from 15,284 s to 20,233 s. Stem-mismatch clips stay in review, which is where the labeled voice still is.

On this sample, 0.06 is a conservative setting. The labeled evidence for raising it is 12 clean tagger-veto clips, and the unlabeled library would gain about 4,949 s of confirmed time at 0.15 under the approximation above. I have not changed the live threshold. 275 clips in the sample are still unlabeled, and a later pass on those marks is the check I want before I move the knob.

## What this sample cannot say

**Recall is still open.** Part 1 asked two questions: whether confirmed clips are voice-free, and how many real instrumental stretches I am throwing away. This sample answers the first on 61 clips. Measuring missed instrumental time needs labels on stretches the pipeline never emitted.

**The remaining 275 marks still matter.** The current scores are a freeze of 125 labels. If the next batch of listening changes the tagger-veto story, the sweep changes with it.

**Stem retune needs another separation run.** The interesting remaining errors are stem-mismatch clips: the stem has energy, the tagger stays quiet, and sometimes there is still voice. Fixing that means changing the level detector, and the stems for that experiment are gone.

## What I'd tell myself at the start

1. **Score the two folders separately.** A pooled accuracy number would have hidden the useful split: confirmed clips are mostly clean, and review clips are a mixed pile.
2. **Keep the uncertain bucket, then listen to it.** The disputed folder is where the eval earned its keep. Without it I would have had a precision number and no idea that the tagger veto was discarding clean orchestra.
3. **Sweep the knob you stored.** PANNs scores in the manifests made a threshold sweep cheap. Stem scores without the stems did not.
4. **Finish the sample before retuning.** The sweep says raising the veto looks safe on this labeled slice. That is a reason to label the remaining 275 clips, then decide.

## What's next

The confirmed folder is usable on this sample: 60 of 61 labeled clips were voice-free. The review folder still holds usable instrumental time. Most of the labeled review clips were clean, and the ones that still had voice were the stem-mismatch cases the tagger missed.

I still need recall labels, the rest of the 400-clip sample, and a later look at speed. The speed problem from Part 1 is unchanged: the L4 run was roughly real time, and the cause is still unprofiled.
