# Welcome to the Membrane-Assisted-Panel-Model wiki!




I started this project so that fellow engineers and researchers can use my developed model to assess the performance of their membrane-assisted radiant panel design. I present here a thermophysical model that can be used to predict the membrane temperature and cooling capacity of a membrane-assisted radiant panel. 

This wiki contains two variations of the model:
* The first will be referred to as the "Base Model". This model accepts environmental conditions and panel design parameters. It then returns the membrane temperature and cooling capacity of the panel, along with other relevant operational characteristics and temperatures. This model requires only Python to run.

* The second iteration is the Building Performance Simulation model, otherwise known as the "BPS Model" and was created to facilitate the integration of the Base Model within a Building Simulation tool. The code was designed specifically for TRNSYS, however, one should be able to modify the code so that it can interact with other Building Performance Simulation tools, such as EnergyPlus.

Detailed information regarding the operation of the model may soon be published in a journal, but can also be found in the master's thesis that this project is based on [1].

## Project Background

Radiant cooling is an alternative to conventional air conditioning as it provides sensible cooling radiantly to occupied spaces. Research has shown that it is generally more energy-efficient relative to conventional air conditioning, and can provide occupants with better thermal comfort. However, one drawback of this technology is that the cooling output of a radiant panel is limited by the dew point of the air in the occupied environment, making it unfeasible to provide sufficient cooling in hot and humid climates without additional dehumidification. Membrane-assisted radiant panels were designed to solve this problem, as the panel's chilled surface is isolated from the humid air surrounding the panel, allowing for sub-dewpoint cold surface temperatures and a higher cooling capacity.

This idea was first proposed by Morse in 1963 [2] and is currently being developed by a team of international researchers[3][4]. Below is the Cold Tube pavilion that was constructed in Singapore to demonstrate this technology. 

<p align="center">
  <img src="https://github.com/BDRG-Radiant-Panel-Model/Membrane-Assisted-Panel-Model/blob/main/Wiki_Images/ColdTubeInsideFinal.JPG" width="500">
</p>


The models presented here are an outcome of the research conducted during my master's and will hopefully soon be published.

Thanks for coming! I am currently working on creating the Github for this project so it'll be a little while before it is nice and polished

## References
[1] Sheppard D. Integrating membrane-assisted radiant cooling panels in building energy simulation (Doctoral dissertation, University of British Columbia).

[2] Morse RN. Radiant cooling. Architectural Science Review. 1963 Jun 1;6(2):50-3.

[3] Teitelbaum E, Rysanek A, Pantelic J, Aviv D, Obelz S, Buff A, Luo Y, Sheppard D, Meggers F. Revisiting radiant cooling: condensation-free heat rejection using infrared-transparent enclosures of chilled panels. Architectural Science Review. 2019 Mar 4;62(2):152-9.

[4] Teitelbaum E, Chen KW, Aviv D, Bradford K, Ruefenacht L, Sheppard D, Teitelbaum M, Meggers F, Pantelic J, Rysanek A. Membrane-assisted radiant cooling for expanding thermal comfort zones globally without air conditioning. Proceedings of the National Academy of Sciences. 2020 Sep 1;117(35):21162-9.
