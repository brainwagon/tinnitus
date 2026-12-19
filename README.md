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

## Make notched music

Below the test is a tool that applies the notch to your own music. Enter your pitch (it is filled in from the test or from your last saved result), choose a one-octave or half-octave notch, and drop in a WAV or MP3 file. The file is processed in the browser and never uploaded.

- **Filter:** a 32nd-order Butterworth low-pass at the lower edge plus a 32nd-order Butterworth high-pass at the upper edge, rendered with an `OfflineAudioContext`. Outside the notch the music is unchanged. Each edge is down 3 dB, and the band is down about 17 dB just inside an edge and more than 90 dB at the centre. If the result would clip, the whole file is turned down just enough to prevent it.
- **Preview:** play the original and the notched version, switching between them at the same point in the song. Previews follow the page's Volume control.
- **Save:** as 16-bit WAV (with dither) or 192 kbps MP3. The original sample rate is kept, except that MP3 is limited to 48 kHz. MP3 encoding uses [lamejs](https://github.com/zhuker/lamejs) 1.2.1, loaded from cdnjs with an integrity hash only when you save an MP3, so saving MP3 needs an internet connection.
- **Inside Claude:** the hosted page saves through Claude's downloads feature, which asks you to confirm each save and accepts MP3 but not WAV. Open `index.html` directly in a browser to save WAV.

Re-encoding an MP3 loses a little quality each time, so start from a WAV (or the best copy you have) when you can.

## Volume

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

- `index.html`: the whole test and the notch tool, as one page. Open it in a modern browser (it uses the Web Audio API), or use the live page above. Its only outside dependency is lamejs, loaded when you save an MP3.
- `README.md`: this file.
