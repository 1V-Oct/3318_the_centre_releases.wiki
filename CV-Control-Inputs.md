# CV Control Inputs

Each module has configurable inputs. To configure module inputs go to module main screen and select Inputs by pressing Inputs button:

![i1](https://user-images.githubusercontent.com/2561067/137253912-66c64e6b-bffa-4d3d-93e4-49f0fc7a85af.png)


## Input Controllers

Each individual input can be assigned:
* Value
* Physical Input (knob or CV jack)
* Virtual Input (control from other internal module)

## Understanding Inputs

### Level Attenuator CV controller

Each input can have from 1 to 4 parameters. The most typical input will consist of 3 inputs:
* Level
* Attenuator
* CV

The input value is calculated from formula: 

```Input Value = Level + Attenuator * CV```

![i2](https://user-images.githubusercontent.com/2561067/137253915-bfc3bdfa-e30b-451e-b75d-a33d62162c95.png)


### Assigning Knobs to inputs

In the screenshots above we have LFO. To control LFO rate with knob:
Select Frequency Coarse -> LVL and select: LVL 1

![i3](https://user-images.githubusercontent.com/2561067/137253922-6e67f071-2f75-4722-b215-15f8a7bff224.png)

Now the LFO rate can be controlled with knob. To control LFO rate with external CV please select CV and select input from CVX 1.


### Assigning CV to inputs

Now by patching external LFO to CV input 1 we can control rate of LFO.

![i4](https://user-images.githubusercontent.com/2561067/137253926-2b8ae3c9-44cb-499f-ad32-55e8f57d880c.png)


### Virtual Input

In case we want to have one internal module modulate another we can use virtual CV inputs. Virtual Input is just an output of another module that is not directed to Audio Output but can be used as internal modulation signal.

Usually modules have multiple CV outputs and for example currently LFO can output following CV controls:
* LFO/LFO - LFO output as CV control
* LFO/RST - Phase Reset Trigger as CV output

Those outputs can be connected to other modules (or to the same module) to modulate parameters of the modules. For example ENV/ENV - which is output of AHDSR Envelope can be connected to VCA Modulatation.

### _EXAMPLE_

Let's add VCO and LFO. Let's set VCO output buffer to VOUT1 and LFO output buffer to VOUT2 (see [[Inputs and Outputs|Inputs and Outputs]]

![ix1](https://user-images.githubusercontent.com/2561067/137256403-0c00658f-25cb-43bb-9966-cdf03dea2344.png)

Now let set Coarse Frequency of LFO to LVL 8 knob

![ix2](https://user-images.githubusercontent.com/2561067/137256407-66dd9e48-823d-4707-b84e-794bb90040df.png)

By turning Level 8 Knob we can see that VOUT 2 changes from low rate LFO to audible frequency

Now let's modulate VCO AM (Amplitude Modulation) with LFO:

![ix4](https://user-images.githubusercontent.com/2561067/137256409-250613ab-8011-4932-ba2b-f36451f72ad0.png)

In the above:

Level is controlled by Knob LVL 1
Attenuation is controlled by Knob LVL 2
CV input is controlled by output of LFO/LFO - which is LFO output.

