## Mono Master section:

- **Volume** = Master volume. To get the best possible signal to noise ratio, it is best to leave it a 15.

- **Vel->Vol** = When activated velocity will control Master volume.

- **Reset/Init** = Resets AIASS to its default setting. Warning! All unsaved settings will be lost when pressing "Reset/Init".

- **Play Mode** =
    - _Retrigger_ - Notes are retriggered every time a key is pressed, but if more than one key is held, the note will return to its previous pitch after the second key is released,
    - _Legato_ - Notes are played Legato, i.e. the pitch "glides" between notes.
    - _Last step_ - Notes are retriggered every time a key is pressed, and if more than one key is held the previous note will be cut off.

- **Activity LEDs** = Indicates notes on and off

## Oscillator and envelope section:

There are 3 oscillators on a SID chip, each with its own ADSR envelope hardwired to the VCA (Voltage Controlled Amplifier), i.e. creating a volume envelope. The filter is not connected to an envelope on the SID chip by design. However, there are ways around this as described in the tips section.

### Osc Pitch

The oscillator pitch can be changed using the:
- **Oct** = Changes the oscillator pitch up or down in one octave steps
- **Semi** = Changes the oscillator pitch up or down in semitone steps
- **Cent** = Fine tunes the oscillator pitch

### ADSR envelope and Pulse Width

- **ADSR** = As mentioned above, each oscillator has its own ADSR envelope. It allows control of the Attack, Decay, Sustain and Release time of each oscillators VCA (Volume envelope).
- **Pulsew.** = This controls the Pulse Width for each oscillator. It is particularly useful when using the Pulse waveform.

## Waveforms and Noise

Each oscillator has three waveforms, **Pulse** , **Saw** and **Triangle** , plus **Noise** . Several waveforms can be selected at the same time. However, the noise can not be combined with the other waveforms.

- **Ringmod** = Ring modulation. This effect is most audible when the Triangle wave is activated but experiment with different settings to create different timbres.
- **Sync.** = Syncs the oscillators to each other. This will only work in mono mode, not in poly.

## Filter section

Filter activation buttons =The filter is activated for each oscillator separately (oscillator 1-3). You also have to select which filter type to use:
- **LP** = Low Pass
- **BP** = Band Pass
- **HP** = High Pass

All filter types can be freely combined.
- **External input** button = There is also an option to activate the filter for the external input. This will raise the noise level since the input of a SID-chip is quite noisy by design. Actually, the SID-chip in whole is pretty noisy, but that is part of the charm. As mentioned above, please be careful about what you connect to the input of the SID-chip. SID-chips are old and very sensitive to electrical spikes and too high voltages.
- **3off** = When activated, this disconnects Oscillator 3 from the audio path. If you also bypass Oscillator 3 in the filter section it can instead be used for modulation purposes.
- **SID-chip model button** = There are two main types of SID-chip, the 6581-version and the newer 8580-version. The main difference is the filter. The 8580-version has an updated filter where the resonance control is more effective. The cutoff characteristics are also different between the two chips. If the button shows "6581", AIASS is in 8580 mode and vice versa. Try both modes, it might sound nice.
- **Freq.** = Changes the filter Cutoff Frequency for all oscillators which have their filter activated.
- **Res.** = Changes the Resonance amount for all oscillators which have their filter activated.


