## ENV - AHDSR Envelope Generator

This module generates AHDSR (Attack - Hold - Decay - Sustain - Release) envelopes that are useful to modulate sound (typical usage: modulate amplitude of VCA to enclose sound from oscillator input)

![e1](https://user-images.githubusercontent.com/2561067/139539047-30464a3e-8d59-4545-bab7-328b14e0d23b.png)

Envelopes have 4 slopes (AHDR) that have defined length in seconds or milliseconds and every of those slopes can be curved with exponential curve. Each of those parameters can be assigned a knob in Inputs.

Parameter S (Sustain) is a single point that does not have lasting time but it is a level of sound that will be sustained when the gate (pressed key on keyboard) lasts.

Envelope is triggered by gate on and as long generates envelope of AHD and sustains output at the level of S value (input setting). After release of key press (gate off) the envelope goes into last stage of release mode and decays to 0V output.

Envelope can be changed by assigning knobs or CV inputs in the Inputs section (dynamic envelope) or can be edited in envelope editor thus not requiring any inputs (static envelope).

To edit envelope in editor press SELECT (encoder down). 

![e2](https://user-images.githubusercontent.com/2561067/139539048-df4edf74-61b6-4d03-b995-73599b3da0f4.png)

Now you can select the section of envelope you want to edit. The orange strip will move between sections and the indicator box will move between texts showing lengths/levels of sections.

By pressing SELECT again we are entering the section edit mode.

![e3](https://user-images.githubusercontent.com/2561067/139539049-5a90b131-8d9c-4a5e-b45e-dadd311dde44.png)

### Editing Section of Enevelope

**Button 1 cycles through 3 settings:**

**Enc**      - use encoder to adjust value - adjustments are done in cents or 0.01 out of 1.0 value in encoder increments

**Enc10**   - use encoder to adjust value - adjustments are done in tenths or 0.1 out of 1.0 value in encoder increments (20 steps of encoder to get from -1.0 to 1.0)

**Lvl8**     - use Level 8 knob to change value quickly and smoothly


**Button 2 changes between editing Length or Curvature of selected section of envelope**

**Crv**      - edit curvature

**Len**.     - edit length

### ENV Settings

**Audio Output** - Output of generated envelope for usage with external modules. See [[Inputs and Outputs|Inputs and Outputs]]. For usage as modulation for internal modules it is good to set output to VBuf.


### ENV Inputs

**Attack** - length of Attack section

**Hold**   - length of Hold section

**Decay**  - length of Decay section

**Sustain**  - level at the Sustain section on envelope (stays as long as gate is on)

**Release**  - length of Release section

**Gate**   - trigger for generation of envelope. Usually set to either internal gate or CVY (Gate input from external module)

**Attack Curve** - curvature of Attack section

**Decay Curve** - curvature of Decay section

**Release Curve** - curvature of Release section

_Hold section does not have curve as it is always flat at maximum level. Sustain section does not have curve as it is set level at gate open as Attack, Hold and Decay sections completed_

### ENV Modulation Outputs

ENVx - ENV    - Output of generated Envelope to be used as CV input of other module


### Hints and Tips

To build simplest patch add VCO, ENV and VCA.

VCO:

- Settings: set output to VBuf

- Inputs: set Input NOTE-VOCT to V/OCT1

ENV:

- Settings: set output to VBuf

- Inputs: set Input GATE-CV to CVY1

VCA:

- Settings: Audio Input 1 - VCO

- Inputs: set GATE-LVL to 0.0 and GATE-CV to ENV-ENV


Now you can use external keyboard connected by Gate to CVY1 and Pitch to V/OCT1 to play simple sounds. Edit envelope to see the impact on sound generation. Short Attack section makes for punch sounds.

***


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