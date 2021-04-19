At present, the model is not designed to be easily adaptable to different room sizes and panel orientations. Using the provided files, a room with a floor area of 250 m<sup>2</sup> and 15 occupants is simulated. However, the results of the simulation are meant to reflect an office space of 1000 m<sup>2</sup>, as 2 of the simulated walls are adiabatic.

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

The view factors from the center of the panel to the 5 room surfaces surrounding the panel need to be entered on line 450. See line comment for the order they should be entered. The view factor for the floor has the format (#-total_Panel_toHumans_F). This is because the view factor from the panel to the floor is partially obstructed by the occupants, so the (#) should be the unobstructed view factor. 

Finally, on line 662, the average view factor from one occupant to another is entered, which is then multiplied by the # of occupants minus 1. This is a crude way of taking into account the effects of occupants on another occupant's MRT, and will be improved in future model development.

## Inputs and Outputs

### Inputs

* **T_air1:** Air temperature of occupied space [C]
* **RH1:** Relative humidity of occupied space [%]
* **DeHumid_Sched:** Ignore, indicates if the humidifier should turn on
* **T_dewpoint1:** Dewpoint temperature of occupied space [C]
* **T_wall(N,S,E,W,F,R):** Surface temperatures of the North, South, East, West, Floor, and Roof of the occupied space
* **T_inlet1:** Temperature of water entering the panel
* **hot_side_flow_rate:** Flow rate of water entering the panel
* **Day_of_year:** The day of the year
* **Occ_Schedual_input:** Is simulated space occupied during this timestep [1 for yes, 0 for no]
* **Heatpump_temp_signal:** Ignore

