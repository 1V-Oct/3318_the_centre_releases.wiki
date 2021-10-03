# Introduction

The Centre is basically modular in modular. It can run multiple modules (different modules) and those modules can either be independent from each other or they work together to create sound. However all the modules that are currently running on The Centre form a PATCH also known as PRESET.

# SD Card

** NEVER REPLACE SD CARD WITH ANOTHER SD CARD IN RUNNING MODULE - ALWAYS RESET MODULE IF YOU CHANGE TO A DIFFERENT SD CARD **

SD Card is expected to have following structure:
```|
|-presets
|-tables
|-midi
|-shapes
```
'presets' - contains saved patches that can be Saved/Loaded from "Patch" Menu

'tables'  - should be filled with wavetables and samples

'midi'    - this is where MID files should be stored (for example for DRC - Drum Rack)

'shapes'  - LFO shapes are expected to be here (use with LFS - Low Frequency Shaper and not LFO)


## Main Menu

Main Menu screen consists of Status Bar in top, Patch Area in the middle and at the bottom are the labels for buttons.

First column shows loaded modules, second column (purple) shows inputs that current module takes:

```
1    - VOUT 1
1|2  - VOUT 1 and VOUT 2 (Stereo Processing)
XXXn - XXX is the name of module current module takes input from
```

Last column shows where the output of module goes:

```
1    - VOUT 1
1|2  - VOUT 1 and VOUT 2 (Stereo Processing)
V    - Virtual Buffer (Mono)
V|V  - Virtual Buffer (Stereo)

If output is Virtual Buffer then other modules can get input from this module via it's name and index (in case there is more than one) 
```


![main1](https://user-images.githubusercontent.com/2561067/135758521-e1a84bc9-95e9-42d0-89a9-b78217ccdb41.jpg)
![main2](https://user-images.githubusercontent.com/2561067/135758529-192b6c79-05e5-4404-b913-55ffe6699945.jpg)

**Patch** - takes to Patch Menu where Patch can be Loaded and Saved

**Inputs** - Configure Inputs for the module, this will be removed from here

**On/Off** - switch Module On and Off

**Manage** - Cycle to the patch management menu

**Add**    - Add Module (from list)

**Del**    - Remove module (no confirmation)

**Init**   - Empty patch (only OUT - Output Module)

_NOTE: Modules are executed in order therefore OUT must be always a last module and should not be removed - there are rare cases when we need to do so but it will be explained_

## Patch Menu

This screen for now is empty but will be fixed within this week (before 2021.10.10)

![patch1](https://user-images.githubusercontent.com/2561067/135758534-70bd8039-2adb-48b0-979e-6becad4a4f67.jpg)

Of course Load and Save functions work, they allow loading and saving patches aka presets.




