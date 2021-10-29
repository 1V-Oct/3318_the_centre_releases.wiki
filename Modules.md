## LFS - Low Frequency Shaper (Low Frequency Oscillator generating irregular shapes)

This module creates low frequency oscillations of irregular shapes. The shapes can be imported from .shp format.

![s1](https://user-images.githubusercontent.com/2561067/139398455-cc8bc55a-827e-471c-92e3-e53998f5ab37.png)

To load a shape press Select (Encoder down) and navigate in file browser to directory with shapes and press Select again for the desired sample.

Rotating Encoder cycles through shapes in current directory.



### LFS Settings

![s3](https://user-images.githubusercontent.com/2561067/139398468-7222790e-a100-441b-8f9c-f1abeb17cd6f.png)

**Audio Output** - Output of generated shape for usage with external modules. See [[Inputs and Outputs|Inputs and Outputs]]. For usage as modulation for internal modules it is good to set output to VBuf.

**Running Mode** - select from:

   `- Once (Trigger) - shape is generated upon trigger/gate level and stops when finished.`

   `- Continuous     - shape is generated as oscillator and keeps looping. Perfect usage as LFO with arbitrary shape.`

   `- Gate Length    - shape is generated as long as gate is ON.`

**Timing Mode**

   `- BPM - the timing is based on BPM and selected length of note 1/4 for quarter note, 1bar is of length of 1 bar.`

   `- Hz - the timing is based on Hertz as measurement. Setting oscillation frequency in Hertz.`

### LFS Inputs

**Gate** - triggers generation of shape in "(Once) Trigger" or "Gate Length" modes - set in Settings.
**Clock** - Only use in BPM mode. Every 24 clocks one beat is generated to generate BPM. If not set BPM is set to 120bpm as default.
**Frequency Coarse** - sets timing in either Hertz or Note Lengths
**Frequency Fine** - tune the frequency

![s1](https://user-images.githubusercontent.com/2561067/139398455-cc8bc55a-827e-471c-92e3-e53998f5ab37.png) ![s4](https://user-images.githubusercontent.com/2561067/139398474-0c777fc6-41f5-4b20-8f55-c0fb82a25129.png)

_Hz vs BPM modes of LFS Generation_



***


## SMP - Sample Player / Sample Oscillator

This module allows playing samples either in one shot or continuous mode.

![smp1](https://user-images.githubusercontent.com/2561067/137681664-5432dfa7-fa95-4db6-9b1a-6eab6b878e67.png)

To load a sample press Select (Encoder down) and navigate in filebrowser to directory with samples and press Select again for the desired sample.

Rotating Encoder cycles through samples in current directory.

### SMP Settings
![smp-s1](https://user-images.githubusercontent.com/2561067/137681592-279ca7d4-a628-4a99-abd5-9cba920109b8.png)

**Audio Output** - Output of generated audio. See [[Inputs and Outputs|Inputs and Outputs]]

**Running Mode** - select from:

   `- Once (Trigger) - sample plays upon trigger/gate level and stops when finished. Good for single shot samples like drums.`

   `- Continuous     - sample plays in looped mode turning the sample into oscillator. Perfect for Noise Oscillator`

   `- Gate Length    - Sample plays as long as gate is ON. Very good to create different note lengths`


### SMP Inputs

**Note** - a note tracking at which sample will be played
**Gate** - a trigger/gate signal to start sample playback
**AM** - Amplitude Modulation - modulation of volume level

### Resources

Beautiful free noise samples:

[https://www.musicradar.com/news/tech/sampleradar-502-free-noise-hiss-and-crackle-samples-627134](https://www.musicradar.com/news/tech/sampleradar-502-free-noise-hiss-and-crackle-samples-627134)

### Hints and Tips

*DRUMS*

Use SMP as single drum sample triggered by gate signals for example from GAT module (Gate Divider). Use Running Mode: Trigger (Once)

*Sea Waves*

Use SMP as continous sample. Get White Noise from above Resources and run it in Continuous mode (see: Settings). The use LFS with nice triangular shape or LFO with Saw (Use LFO Skew Input to turn Triangle into Saw) and connect LFO or LFS to AM Input of SMP.

Set AM input of SMP to the following:

![smp-am](https://user-images.githubusercontent.com/2561067/137683561-92ca2a67-065a-4a3e-a984-2f11847d3c53.png)