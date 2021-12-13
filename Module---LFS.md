# LFS - Low Frequency Shaper (Low Frequency Oscillator generating irregular shapes)

This module creates low frequency oscillations of irregular shapes. The shapes can be imported from .shp format.

![s1](https://user-images.githubusercontent.com/2561067/139398455-cc8bc55a-827e-471c-92e3-e53998f5ab37.png)

To load a shape press **[SELECT]** (Encoder down) and navigate in file browser to directory with shapes and press **[SELECT]** again for the desired sample.

Rotating Encoder cycles through shapes in current directory.

## Main Menu

* **Edit**   - Invokes Shape Editor
* **Set**    - Invokes Settings of current LFS
* **Inputs** - Inputs Menu for current LFS
* **Back**   - Returns to Patch Menu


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

