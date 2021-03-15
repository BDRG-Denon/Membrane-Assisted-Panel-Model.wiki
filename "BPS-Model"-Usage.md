To run the model, environmental parameters must be provided to the Type169 unit while panel parameters must be set within the Python script. 


## Making changes to the Python Script
### Model Setup
The variables that need to be manually set can be found at the top of the Python script when it is launched. See Base Model -> Usage for more information regarding these variables. Variables that end in TRNSYS.getInputValue(#) are received from the Trnsys environment. 

### Enter viewfactors
The view factors from the panel to the various occupants need to be set on line 143. This is where the location of occupants in the room is specified. In this case, we are modeling 1 occupant located in the center of the room, and 4 located under each of the 4 corners of the panel, as seen in the figure below.

<p align="center">
  <img src="https://github.com/BDRG-Radiant-Panel-Model/Membrane-Assisted-Panel-Model/blob/main/Wiki_Images/officeslide.png" width="500">
</p>

The view factors entered are used for both occupant thermal comfort and determining the radiant temperatures perceived by the panel. On line 144, the total view factor from the panel to human occupants is multiplied by 3, because 15 people were being modeled within the space, but only 5 view factors were entered. 