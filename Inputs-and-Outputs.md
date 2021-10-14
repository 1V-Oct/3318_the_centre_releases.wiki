Please see video tutorial before I can complete this page: 

[https://youtu.be/uAc67MEa3oo](https://youtu.be/uAc67MEa3oo)


***

# Audio Inputs and Outputs

Every module has configurable output. Every module outputs:
* Audio Format
* CV Control Cormat

## Audio Format

### VOUT
While there is no difference in the data sent to those two output types they are differentiated by the destination. **Audio Format** can be sent directly to 4 buffers: VOUT1 to VOUT4 or for Stereo Processing modules to combination of:
* VOUT1+2
* VOUT2+3
* VOUT3+4
* VOUT4+1

The output Audio destination is set in Settings for each module (press Set button inside module)

### Virtual Buffers
Every module can also sent audio data to **Virtual Buffer** aka **VBuf**. Virtual buffer is used to communicate audio between internal modules.

Every module has configurable input.

Module can take it input from VOUT1-4 channels or from Virtual Buffers. To connect Virtual Buffer Output of a module A to Virtual Buffer Input of module B please first make module A to output to VBuf and then select VBuf as input for module B.

### _EXAMPLE_

After adding two modules WTO and VCA we will have:

* WTO output to VOUT 1+2 (Green Rectangle [1|2] on right side shows output channels)
* VCA output to VOUT 1+2 (Green Rectangle [1|2] on right side shows output channels)

Go to WTO Settings and change output to VBuf L/R (Stereo Virtual Buffer)


After this is set, go back to Main Menu and you will notice that Green Rectangle on the right of WTO module changed to [V|V].


Now, select VCA and go to VCA Settings. In Audio Input you can use Encoder to scroll through VOUTs and at the end of the list there will be WTO. Please select WTO.

Now back to main menu:


The Purple Square next to VCA indicates that it's input has been connected to [WTO]

