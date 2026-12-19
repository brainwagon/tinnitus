# Tinnitus pitch finder

A self-guided test that estimates the pitch of your tinnitus, so you can use it to aim a notch filter for notched music therapy.

**Live page:** https://claude.ai/artifact/LqFukTHXdaKvxy9rZmhDo8

## What it does

The page plays pure tones through your headphones and walks you through five steps:

1. **Get ready:** Confirms you are using headphones in a quiet room with the volume low. A test tone helps set the volume.
2. **About your tinnitus:** Records which ear it is in (both, left or right) and whether it sounds like a clear tone or a broad noise.
3. **Rough search:** Plays nine tones from 250 Hz to 11 kHz, three seconds each. You pick the one that sounds closest.
4. **Fine match:** A logarithmic slider lets you move around the chosen tone, with 1% steps. You record three matches, and the slider starts at a random point each time.
5. **Estimate:** Reports the median of the three matches, its nearest musical note, the spread between matches, and a suggested notch range about a third of an octave wide (median ÷ 1.12 to median × 1.12).

Results where the matches disagree, or where the tinnitus was described as noise-like, are flagged.

## Limits

- This is an estimate from a self-test, not a diagnosis. Results depend on volume, mood and the day, and tinnitus pitch can drift over time.
- Some tinnitus has no clear pitch. In that case, the result will not be reliable.
- An audiologist can confirm the pitch with calibrated equipment and check for hearing loss.
- Stop immediately if any tone is painful or uncomfortable. Sudden tinnitus, one-sided tinnitus or tinnitus with hearing loss should be assessed by a doctor.

## Background

Notched music therapy removes a narrow band of frequencies around the tinnitus pitch from music you listen to. The evidence for it is limited and mixed, so treat it as one option to try rather than a proven treatment.

## Files

- `README.md`: this file.

The test itself is hosted as an artifact, linked above. It uses the Web Audio API, so it runs in a modern browser with no installation.
