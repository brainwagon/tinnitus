# Tinnitus pitch finder

A self-guided test that estimates the pitch of your tinnitus, so you can use it to aim a notch filter for notched music therapy.

**Live page:** https://claude.ai/artifact/LqFukTHXdaKvxy9rZmhDo8

## What it does

The page plays pure tones or narrow bands of noise through your headphones and walks you through six steps:

1. **Get ready:** Confirms you are using headphones in a quiet room with the volume low. A 1 kHz test tone helps set the volume.
2. **About your tinnitus:** Records which ear it is in and what it sounds like (a clear tone, a hiss, or a pulse in time with your heartbeat), and whether to match with pure tones or with third-octave bands of noise. For tinnitus in one ear, the test sounds play in the other ear by default, as clinics often do, so they don't mask the tinnitus. One-sided or pulsing tinnitus brings up advice to see a doctor.
3. **Rough search:** Plays nine sounds from 250 Hz to 11 kHz, three seconds each. You pick the closest one, and can mark any you can't hear at a comfortable volume.
4. **Fine match:** A logarithmic slider runs from the band below your choice to the band above it (up to 16 kHz for the top band), so every pitch between bands can be reached. Buttons step by 1% and 6%. You record three matches, and the slider jumps to a random point each time. If a match sits at either end of the slider, the page suggests the neighbouring band.
5. **Octave check:** Plays your median match, one octave below it and one octave above it, in random order, and asks which is closest. Matching a sound an octave out is a common error in pitch matching.
6. **Estimate:** Reports the pitch (after the octave check), its nearest musical note, the spread of the three matches, and two notch ranges: one octave wide (pitch ÷ √2 to pitch × √2), as in the original notched-music study, and a narrower half-octave option. Results can be copied, and saved to a history in your browser so you can compare days.

Results are flagged where the matches disagree, where the tinnitus was described as noise-like or pulsing, or where some sounds were hard to hear.

The volume control works in decibels: 0 is silent, and 1 to 100 runs from −60 to −14 dB full scale. Narrow-band noise is scaled to about the same level as a tone at the same setting.

## Limits

- This is an estimate from a self-test, not a diagnosis. Results depend on volume, mood and the day, and tinnitus pitch can drift over time.
- Some tinnitus has no clear pitch. In that case, the result will not be reliable.
- Nothing is calibrated: levels depend on your device and headphones.
- An audiologist can confirm the pitch with calibrated equipment and check for hearing loss.
- Stop immediately if any sound is painful or uncomfortable. Sudden tinnitus, one-sided tinnitus, pulsing tinnitus or tinnitus with hearing loss should be assessed by a doctor.

## Background

Notched music therapy removes a band of frequencies around the tinnitus pitch from music you listen to. The original study (Okamoto et al., "Listening to tailor-made notched music reduces tinnitus loudness and tinnitus-related auditory cortex activity", *PNAS* 107:1207–1210, 2010) removed a band one octave wide centred on each person's tinnitus pitch. The evidence for the therapy is limited and mixed, so treat it as one option to try rather than a proven treatment.

## Files

- `index.html`: the whole test, as one page with no dependencies. Open it in a modern browser (it uses the Web Audio API), or use the live page above.
- `README.md`: this file.
