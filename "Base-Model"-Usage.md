### Initiating the Model

All distances are in meters and all input temperatures are in <sup>o</sup>C

1. Enter your model performance parameters (lines 11-12). 
   *  deltaT defines the interval by which membrane temperatures are tested. The default value of 0.05 means that temperature values, spaced by 0.05<sup>o</sup>C, will be tested, and the accuracy of the resulting membrane temperature will be ±0.05<sup>o</sup>C. Increasing this value decreases the accuracy of the results, but also decreases computation time.
   * Orientation defines whether you want to model a horizontal or vertical panel. Set to 0 to model a vertical panel, or 1 to model a horizontal panel

2. Enter the panel construction parameters (lines 14-19).
   * panel_height is the height of the chilled surface
   * panel_width is the width of the chilled surface
   * S is the distance between the chilled surface and the surface of the membrane that is facing the chilled surface, otherwise known as the characteristic length of the flow scenario
   * thick_film_2 is the thickness of the panel's membrane
   * E_cs is the emissivity of the chilled surface

3. Enter the environmental parameters that the panel is exposed to (lines 22-29). The parameters included in the script are real measurments that were taken during the Cold Tube experiment (see papers referenced in wiki "Home"). Most of the parameters are entered as lists. This is because the model can simulate the same panel under various different environmental conditions with one run of the script. For example, if you want to simulate the panel exposed to 4 different air temperatures, simply define 4 air temperatures within the list T_air. However, all the lists must have the same number of inputs. For example, if you want the value of the chilled surface to stay the same for each simulation, the same value must be entered in T_cs 4 times. At present, only one wind speed can be entered, but this will be updated shortly.
   * T_cs is the temperature of the chilled surface
   * T_wall is the radiant temperature of the panel's surroundings. This is the temperature measured by a globe thermometer, or similar radiant temperature measuring device. This input must not include the radiant effect of the panel being modeled. See this link for info on how to calculate this: https://en.wikipedia.org/wiki/Mean_radiant_temperature
   * T_air is the ambient air temperature (the temperature of the air surrounding the panel)
   * RH is the relative humidity of the air surrounding the panel (enter as a decimal)
   * Real_Mem_Temp is the temperature that you know the membrane to be under these conditions. This does affect the physics aspect of the model whatsoever. The model will compare the temperature predictions it creates to those defined in this list and will return the average accuracy of the model.
   * wind is the speed of the air near the panel, but not affected by the panel's boundary layer (enter in m/s). 
   * directly below is a commented-out section. Comment-out the previous environmental parameter section and uncomment this section if you want to test different parameters without disturbing the included data.

### Model Outputs
When the Heat_Transfer_Main script is Run, it will output a collection of data pertaining to each simulated scenario. The outputs are as follows:
* Membrane Temperature: The surface temperature of the panel's membrane. Both sides of the membrane are assumed to have the same temperature.
* Radiant Panel Temperature: The temperature of the panel to be used in thermal comfort calculations for a human occupant. 
* Chilled Surface Temperature: The temperature of the chilled surface used in the simulated scenario
* Surrounding Surface Temperature: The radiant temperature of the surfaces surrounding the panel (the temperature measured by a globe thermometer or similar radiant temperature measuring device)
* Air Temperature: The temperature of the air used in the simulated scenario

Q<sub>1-4</sub> Describe the heat transfer balance affecting the membrane. Positive values mean that the neat heat exchange results in thermal energy being transferred into the membrane, while negative values mean that thermal energy is leaving the membrane.
* Q<sub>1</sub>: The net convective exchange between the membrane and the air surrounding the panel.
* Q<sub>2</sub>: The net radiant energy absorbed by the membrane that was emitted by the chilled and surrounding surfaces.
* Q<sub>3</sub>: The net convective exchange between the membrane and the chilled surface (internal convection within the panel).
* Q<sub>4</sub>: The net radiant energy emitted by the membrane. This is equal to the total energy emitted by the membrane, minus the energy that is reabsorbed after being emitted by the membrane.





