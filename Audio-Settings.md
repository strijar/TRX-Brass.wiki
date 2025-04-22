### Speaker equalizer

Рarametric 3-band equalizer settings to change the frequency response of the sound through the speaker

| Label        | Freq Hz   | Band width | Gain dB   |
|--------------|-----------|------------|-----------|
| Speaker EQ 1 | 50-800    | 1-9        | -24...+12 |
| Speaker EQ 2 | 800-1600  | 1-9        | -24...+12 |
| Speaker EQ 3 | 1600-3200 | 1-9        | -24...+12 |

### Mic equalizer

Рarametric 3-band equalizer settings to change the frequency response of the microphone sound

| Label     | Freq Hz   | Band width | Gain dB   |
|-----------|-----------|------------|-----------|
| Mic EQ 1  | 50-800    | 1-9        | -24...+12 |
| Mic EQ 2  | 800-1600  | 1-9        | -24...+12 |
| Mic Eq 3  | 1600-3200 | 1-9        | -24...+12 |

### Mic filter

Microphone Bandpass Filter settings

| Label      | Low freq (Hz) | High freq (Hz) | Transition (Hz )|
|------------|---------------|----------------|-----------------|
| Mic filter | 50-800        | 2000-3200      | 50-200          |

### Denoise

Audio noise reduction settings

| Label                    | Data     |
| -------------------------|----------|
| Denoise reduction amount | 0-20     |
| Denoise smoothing factor | 0-100    |
| Denoise whitening factor | 0-100    |
| Denoise noise scale type | List     |
| Denoise noise rescale    | 0-12     |
| Denoise filter threshold | -10..+10 |

* reduction amount - Sets the amount of dBs that the noise will be attenuated. It goes from 0 dB to 20 dB
* smoothing factor - Percentage of smoothing to apply. Averages the reduction calculation frame per frame so the rate of change is less resulting in less musical noise but if too strong it can blur transient and reduce high frequencies. It goes from 0 to 100 percent
* whitening factor - Percentage of whitening that is going to be applied to the residue of the reduction. It modifies the noise floor to be more like white noise. This can help hide musical noise when the noise is colored. It goes from 0 to 100 percent 
* noise scale type - Type of algorithm used to scale noise in order to apply over or under subtraction in different parts of the spectrum while calculating the reduction
  + a-posteriori snr scaling using the complete spectrum
  + a-posteriori using critical bands
  + using masking thresholds
* noise rescale - Strength in which the reduction will be applied. It uses the masking thresholds of the signal to determine where in the spectrum the reduction needs to be stronger. This parameter scales how much in each of the frequencies the reduction is going to be applied. It can be a positive dB value in between 0 dB and 12 dB
* filter threshold - Sets the SNR threshold in dB in which the post-filter will start to blur musical noise. It can be a positive or negative dB value in between -10 dB and 10 dB
