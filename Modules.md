## LFS - Low Frequency Shaper (Low Frequency Oscillator generating irregular shapes)

This module creates low frequency oscillations of irregular shapes. The shapes can be imported from .shp format.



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