Please see video tutorial before I can complete this page: 

[https://youtu.be/uAc67MEa3oo](https://youtu.be/uAc67MEa3oo)


***

# Audio Inputs and Outputs

## Audio Output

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

## Audio Input
Every module has configurable input.

Module can take its input from VOUT1-4 channels or from Virtual Buffers. To connect Virtual Buffer Output of a module A to Virtual Buffer Input of module B please first make module A to output to VBuf and then select VBuf as input for module B.

### _EXAMPLE_

Add WTO and VCA. After adding two modules WTO and VCA we will have:

![wtovca1](https://user-images.githubusercontent.com/2561067/137251131-fbf35443-57fd-4bdc-8058-52002282347c.png)


* WTO output to VOUT 1+2 (Green Rectangle [1|2] on right side shows output channels)
* VCA output to VOUT 1+2 (Green Rectangle [1|2] on right side shows output channels)


Go to WTO Settings and change output to VBuf L/R (Stereo Virtual Buffer)

![wto1](https://user-images.githubusercontent.com/2561067/137251198-0efd5b59-d26b-4a0e-970d-d0864ab39d70.png)

After this is set, go back to Main Menu and you will notice that Green Rectangle on the right of WTO module changed to [V|V].

![main2](https://user-images.githubusercontent.com/2561067/137251347-bb6a4830-3db0-4743-829e-6f6df1352944.png)

Now, select VCA and go to VCA Settings. In Audio Input you can use Encoder to scroll through VOUTs and at the end of the list there will be WTO. Please select WTO.

![vca1](https://user-images.githubusercontent.com/2561067/137251257-a90281b9-b416-403b-87d1-198f31aec628.png)

Now back to main menu:

![main3](https://user-images.githubusercontent.com/2561067/137251391-3776fee4-d37a-485e-843b-972cda34d578.png)

The Purple Square next to VCA indicates that it's input has been connected to [WTO]

