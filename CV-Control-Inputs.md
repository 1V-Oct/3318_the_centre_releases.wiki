# CV Control Inputs

Each module has configurable inputs. To configure module inputs go to module main screen and select Inputs by pressing Inputs button:

![1](https://user-images.githubusercontent.com/2561067/137258527-6902f6ad-01c4-402a-9db0-6adcfd2bc536.png)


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

![2](https://user-images.githubusercontent.com/2561067/137258534-95391cd1-a434-4ff3-b49f-6faafd21a6b5.png)


### Assigning Knobs to inputs

In the screenshots above we have LFO. To control LFO rate with knob:
Select Frequency Coarse -> LVL and select: LVL 1

![3](https://user-images.githubusercontent.com/2561067/137258538-48c101e3-27af-40b2-944f-941b8f943c81.png)

Now the LFO rate can be controlled with knob. To control LFO rate with external CV please select CV and select input from CVX 1.


### Assigning CV to inputs

Now by patching external LFO to CV input 1 we can control rate of LFO.

![4](https://user-images.githubusercontent.com/2561067/137258541-218b2bd5-d457-4d42-8579-c5173e7d8309.png)


### Virtual Input

In case we want to have one internal module modulate another we can use virtual CV inputs. Virtual Input is just an output of another module that is not directed to Audio Output but can be used as internal modulation signal.

Usually modules have multiple CV outputs and for example currently LFO can output following CV controls:
* LFO/LFO - LFO output as CV control
* LFO/RST - Phase Reset Trigger as CV output

Those outputs can be connected to other modules (or to the same module) to modulate parameters of the modules. For example ENV/ENV - which is output of AHDSR Envelope can be connected to VCA Modulatation.

### _EXAMPLE_

Let's add VCO and LFO. Let's set VCO output buffer to VOUT1 and LFO output buffer to VOUT2 (see [[Inputs and Outputs|Inputs and Outputs]]

![5](https://user-images.githubusercontent.com/2561067/137258543-b0a4a85f-96f3-4140-8261-a0cc16379f9c.png)

Now let set Coarse Frequency of LFO to LVL 8 knob

![6](https://user-images.githubusercontent.com/2561067/137258546-c4370007-2705-492f-ab19-436b04005776.png)

By turning Level 8 Knob we can see that VOUT 2 changes from low rate LFO to audible frequency

Now let's modulate VCO AM (Amplitude Modulation) with LFO:

```
AM Parameters:
LVL - LVL 1
ATT - ATT 1
CV  - LFO/LFO
```
![7](https://user-images.githubusercontent.com/2561067/137258548-0c41ba25-df29-422c-8cb8-8c5f08239e99.png)


In the above:

Level of VCO AM is controlled by Knob LVL 1
Attenuation of AM CV is controlled by Knob LVL 2
CV input is controlled by output of LFO/LFO - which is LFO output.

By changing Level 8 we change frequency of LFO and with Level 1 and Attenuator 1 kbobs we can scale the magnitude of Amplitude Modulation of VCO by LFO.

Now we can go to main menu and select Patch by pressing Patch button (here you can save and load your patches).
By default this menu shows control assignments to physical controls:

Below you can see that LVL1 and LVL8 knobs are assigned to VCO and LFO respectively and control AM and FRQC parameters. Attenuator 1 is assigned to VCO and also controls AM.

 ![p1](https://user-images.githubusercontent.com/2561067/137259292-281071f2-b636-41d9-91cc-a024bce66e72.png) ![p2](https://user-images.githubusercontent.com/2561067/137259298-865fffca-95ce-49f9-afec-d6fe14b3b42d.png)