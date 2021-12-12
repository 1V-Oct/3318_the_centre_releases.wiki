# Wavetable Editor (for WTO)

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

To enter Wavetable Editor push **[SELECT]** button in the WTO main screen and keep it pressed for around 1 second. Wavetable Editor will be activated with no tables.

The first step of editing wavetable is to adjust desired length (number of waveforms) per wavetable. In main menu select **_"Len"_** parameter and press **[SELECT]** (encoder) to change number of steps.

![we_len](https://user-images.githubusercontent.com/2561067/145704075-56293add-a2a7-41a3-a83d-09c173779188.png)

The next step is to load at least two waveforms into two slots. Usually this will be slot 1 (Pos: 1) and slot 64 (Pos: 64). It's done by selecting slot **_"Pos"_** and then pressing "File" button and selecting waveform. There is set of waveforms prepared in repository:

[https://github.com/1V-Oct/the_centre_waveforms](https://github.com/1V-Oct/the_centre_waveforms) (and can be downloaded from its Releases section)

1. Select Pos: 1 (Blue Rectangle)

![we_pos1](https://user-images.githubusercontent.com/2561067/145704076-447cca63-8db4-4961-9679-dc0e556f1325.png)

2. Press **"Files"** button and then press **[SELECT]** button to select waveform to load.

![we_file_before_load](https://user-images.githubusercontent.com/2561067/145704073-32155e4f-02ff-4585-8272-1f2ed9f79c2d.png)      ![we_file_after_load](https://user-images.githubusercontent.com/2561067/145704072-40b3c2f8-c6f6-4c47-a412-6d2348aa3df3.png)

The waveform changes colour from CYAN to GREEN to indicate that there is a waveform at this location.

* GREEN - a FIXED waveform in the memory
* CYAN - an INTERPOLATED waveform between two FIXED (GREEN waveforms)

3. After loading waveform, press [Tables] button, select Pos: 64 and load another waveform in that slot.

![we_pos64](https://user-images.githubusercontent.com/2561067/145714591-cc0fb12a-b0a7-4bc6-bf7c-0c29b1acf266.png)

4. Now by rotating **ENCODER** we can see interpolated waveforms (CYAN colour) at different positions and fixed (loaded) waveforms (GREEN colour) at positions 1 and 64.

[![out](https://user-images.githubusercontent.com/2561067/145714582-47bfddd3-6527-4585-b856-eeadc825f3da.gif)](![out](https://user-images.githubusercontent.com/2561067/145714582-47bfddd3-6527-4585-b856-eeadc825f3da.gif))