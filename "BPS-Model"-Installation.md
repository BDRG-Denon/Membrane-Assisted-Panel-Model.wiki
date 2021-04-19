This page will walk you through how to set up the python script to operate within TRNSYS. Please be aware that setting up the interaction between TRNSYS and Python can be difficult and additional troubleshooting may be required. I would recommend first coupling TRNSYS with a simple Python script to ensure that the coupling process is working before attempting to use the complicated model presented here. These instructions do not cover the coupling of Python and TRNSYS. 

1. Install/set up TRNSYS
2. TRNSYS interacts with Python using Type169. This is found under Utilities -> Calling External Programs -> Python -> Direct Call
3. Open Type169. Under the Parameters tab, set Number of Inputs to 15, and Number of Outputs to 24
4. Name the values found in the Inputs and Outputs tab. See the pictures below. A description of each input and output is given on the "Usage" page of this wiki. Values aren't really important, set them to what is shown in the images.

### Inputs
<img src="https://github.com/BDRG-Denon/Membrane-Assisted-Panel-Model/blob/main/Wiki_Images/In1.PNG" width="500">
<img src="https://github.com/BDRG-Denon/Membrane-Assisted-Panel-Model/blob/main/Wiki_Images/In2.PNG" width="500">

### Outputs
<img src="https://github.com/BDRG-Denon/Membrane-Assisted-Panel-Model/blob/main/Wiki_Images/Out1.PNG" width="500">
<img src="https://github.com/BDRG-Denon/Membrane-Assisted-Panel-Model/blob/main/Wiki_Images/Out2.PNG" width="500">
<img src="https://github.com/BDRG-Denon/Membrane-Assisted-Panel-Model/blob/main/Wiki_Images/Out3.PNG" width="500">


5. Under the Special Cards tab, insert the full path to the file location.

<img src="https://github.com/BDRG-Denon/Membrane-Assisted-Panel-Model/blob/main/Wiki_Images/Im3.PNG" width="500">

6. Repeat steps 2 and 3 in the [Base Model Installation Wiki](https://github.com/BDRG-Radiant-Panel-Model/Membrane-Assisted-Panel-Model/wiki/%22Base-Model%22-Installation) in the Python file.

7. On line 120, enter the location of the Excel file that contains average daily temperatures, an example of which is included in the project files.

8. You'll likely want to set up a Type 56 Multi-zone building, but other ways of simulating a space are available. Details on how to set up a building model and the mechanical system is outside the scope of this guide, but the included TRNSYS files can be used as a reference.