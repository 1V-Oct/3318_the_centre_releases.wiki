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

In case we want to have one internal module modulate another we can use virtual CV inputs.

Let's add VCO and LFO. Let's set VCO output buffer to VOUT1 and LFO output buffer to VOUT2 (see 

![i4](https://user-images.githubusercontent.com/2561067/137255332-c1429704-f8f7-4fcd-a44a-49de17b30dc9.png)