Wavetable editor allows creating wavetables by selecting base table modulate it with different parameters and then remodulate it again.

Each wavetable consists of number of waveforms. Each wavetable can be loaded from wavetable file which should be always prepared as:
* 2048 points per each waveform
* 48000 Hz (this does not matter but is better for portability)
* floating point format (not mandatory but this is more standard)
* ideal length is of 64 waveforms per wavetable
* ideal format is WAV (but extra formats will be supported in near future)

Wavetable editor allows editing wavetables that vary between 1 and 64 waveforms per table.

Wavetable editor is consists of two paths for tables.
1. Wavetable morphing - it is using interpolation between wavetables at different steps
2. Parameter morphing - it is using interpolation between modulating parameters at different steps

To enter Wavetable Editor push [SELECT] button and keep it pressed for around 1 second.

The first step of editing wavetable is to adjust desired length (number of waveforms) per wavetable. In main menu select "Len" parameter and press [SELECT] (encoder) to change number of steps.


The next step is to load at least two waveforms into two slots. Usually this will be slot 1 (Pos: 1) and slot 64 (Pos: 64). It's done by selecting slot 
