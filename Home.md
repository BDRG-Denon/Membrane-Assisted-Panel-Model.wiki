# Welcome to the Membrane-Assisted-Panel-Model wiki!




I started this project so that fellow engineers and researchers can (hopefully) easily integrate my work into their projects. I present here the thermophysical model that can be used to predict the membrane temperature and cooling capacity of a membrane-assisted radiant panel. 

This wiki contains two variations of the model:
* The first will be referred to as the "Base Model". This model accepts environmental conditions and returns the membrane temperature and cooling capacity of the panel. 

* The second iteration is the Building Performance Simulation Integration model, otherwise known as the "BPS Model" and was created to facilitate the integration of the Base Model within a TRNSYS environment. However, one should be able to modify the aspects of the code that receive and distribute information with the TRNSYS environment so that the "BPS Model" can interact with other Building Performance Simulation tools, such as EnergyPlus.

## Project Background

Radiant cooling is a technology that can provide sensible cooling to occupied spaces. Research has shown that is is more energy-efficient relative to conventional air conditioning, and can provide occupants with better thermal comfort. However, one drawback of this technology is that the cooling output of the radiant panels is limited by the dew point of the occupied environment, meaning it can be unfeasible to provide sufficient cooling in hot and humid climates. Membrane-assisted radiant cooling was designed to solve this problem, as the panel's chilled surface is isolated from the humid air surrounding the panel, allowing for sub-dewpoint cold surface temperatures and a higher cooling capacity. The purpose of this project is to allow for the simulation of a building that uses this technology. 

This idea was first proposed by Morse in 1963 [1] and is currently being developed by a team of international researchers[2][3]. Below is the Cold Tube pavilion that was constructed in Singapore to demonstrate this technology. 

<img src="https://github.com/BDRG-Radiant-Panel-Model/Membrane-Assisted-Panel-Model/blob/main/Wiki_Images/ColdTubeInsideFinal.JPG" width="500">

The models presented here are an outcome of the research conducted for this paper____.



Thanks for coming :D I am currently working on creating the Github for this project so it'll be a little while before it is nice and polished
