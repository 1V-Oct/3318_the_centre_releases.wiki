Please see video tutorial before I can complete this page: 

[https://youtu.be/uAc67MEa3oo](https://youtu.be/uAc67MEa3oo)


***

# Outputs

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

### _EXAMPLE_

After adding two modules WTO and VCA we will have:

* WTO output to VOUT 1+2 (Green Rectangle on right side shows output channels)
* VCA output to VOUT 1+2 (Green Rectangle on right side shows output channels)