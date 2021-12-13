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

## Waveform Loading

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

Putting Sine at Pos 1, Triangle at Pos 32 and Square at Pos 64 will morph the wavetable from sine through full triangle to square. As long as there is a position without wavetable assigned (lets say Ramp Down at Pos 1 and Ramp Up at Pos 3, then the editor will morph ramp down to ramp up at Pos 2 which will result in a flat line at Pos 2).

## Parameter Editing

Currently Wavetable Editor only implements a few basic parameters and they can be modified by rotating knobs marked LVL1 to LVL5

Current parameters:

* LVL1 - Repeated Through Zero FM
* LVL2 - Ring Modulation with Sine Wave
* LVL3 - Level (amplitude) of Ring Modulation - this knob must be set to meaningful value to make Ring Modulation work
* LVL4 - Wavefolder with Sine Wave
* LVL5 - Quantiser

Parameters can be completely unset for waveform, set for the current position or they will be interpolated if the parameters at the neighbouring positions are set. For example if FM is set at Pos 1 to 0 and at Pos 64 to 0.9 it will be interpolated at all positions from 2 to 63 resulting in wavetable going through increased FM modulation.

There is 5 rectangles at the top of the screen showing the status of parameters

**GREEN**  - the parameter is not set and will be ignored
**BLUE**   - the parameter is set at the current waveform
**RED**    - the parameter is not set at current location but it has been calculated by interpolation of neighbouring parameters


Here are examples of each modulation applied to simple Sawtooth Waveform

No modulation:

[![we_mod_no_mod](https://user-images.githubusercontent.com/2561067/145715834-1b96eee0-8ec4-4ed0-a49e-25e326589fc0.png)](![we_mod_no_mod](https://user-images.githubusercontent.com/2561067/145715834-1b96eee0-8ec4-4ed0-a49e-25e326589fc0.png))


Modulation with FM:

[![we_mod_fm](https://user-images.githubusercontent.com/2561067/145715832-51ebe435-e3a5-448e-8ab1-b608095f8272.png)](![we_mod_fm](https://user-images.githubusercontent.com/2561067/145715832-51ebe435-e3a5-448e-8ab1-b608095f8272.png))

Modulation with Ring Modulator:

![we_mod_ring](https://user-images.githubusercontent.com/2561067/145715835-b3630815-4ae1-45a2-be54-97109370616f.png)

Wavefiolding with Sine:

![we_wavefold](https://user-images.githubusercontent.com/2561067/145715840-3dc2b1c3-a1ac-466a-aba6-cfbf5ff7cec4.png)

Quantisation:

![we_quant](https://user-images.githubusercontent.com/2561067/145715839-ef2dce18-f132-439e-aaf7-e4e274e49ee7.png)

### Parameter Interpolation

After setting Quantizer to certain value at Pos 1 and to 0.0 at Pos 32 the waveform will be morphing like on previous animation although with added quantization that fades out.

![quant_anim](https://user-images.githubusercontent.com/2561067/145716350-e657d155-0081-45d9-b19f-db56f57a60c8.gif)


### Full Wavetable 

After setting parameters at different locations and moving through the same wavetable (starts with Sawtooth and ends with Cosine - like the animation above) we will get completely modified wavetable:

![fullanim](https://user-images.githubusercontent.com/2561067/145716410-4bdbaf39-7fcf-4bf5-9be0-3483644653cf.gif)

## Main Menu

Main Menu consists of 4 functions assigned to buttons:

* **Edit**    - Opens Edit menu (see below)
* **SaveAs**  - Save waveform
* **Files**   - Opens File Menu of Wavetable Editor
* **Back**    - Return to Wavetable Module

_**ENCODER:**_

Use encoder to navigate between Len and Pos options. Press **[SELECT]** (push encoder) to edit those options. Len is number of waveforms in wavetable and Pos is the current waveform position in wavetables.

## Files Menu

* **Edit**    - Opens Edit menu (see below)
* **SaveAs**  - Save waveform
* **Tables**  - Returns to Main Menu
* **Back**    - Return to Wavetable Module

_**ENCODER:**_

Press [SELECT] to open file browser. Rotate encoder to select next/previous waveform from the same directory.

## Edit Menu

### Edit menu Stage 1

* **Copy**    - Copies waveform and parameters from current location and opens _**Edit Menu Stage 2**_
* **Rst PM**  - Resets Parameters at current position
* **Rst WF**  - Resets Waveform at current position (the waveform will get interpolated from neighbouring waveforms)
* **Back**    - Return to Main Menu

### Edit menu Stage 1

* **Clear**   - Clears Copy/Paste buffer and returns to _**Edit Menu Stage 1**_
* **Pas PM**  - Paste only parameters from copy buffer to the current position
* **Pas WF**  - Paste only waveform from copy buffer to the current position
* **Back**    - Return to Main Menu

_**ENCODER:**_

* **Rotate**   - Change position in wavetable
* **[SELECT]** - Burn in parameters and waveform - takes interpolated or fixed parameters and waveform after recalculation and turns it into proper waveform (resets parameters)